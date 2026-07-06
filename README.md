# renovate-config-seek

[![Validate](https://github.com/seek-oss/renovate-config-seek/actions/workflows/validate.yml/badge.svg)](https://github.com/seek-oss/renovate-config-seek/actions/workflows/validate.yml)

Shareable [Renovate] presets for keeping dependencies up to date at [SEEK].

This repo offers two families of presets:

- **`baseline`** – a low-noise preset that only keeps SEEK packages up to date.
- **`default` / `non-critical` / `third-party-major`** – mildly-aggressive presets
  (formerly the `rynovate` repo) that selectively group and schedule all dependencies.

[renovate]: https://renovatebot.com/
[seek]: https://github.com/seek-oss

## Table of contents

- [Presets](#presets)
  - [baseline](#baseline)
  - [default](#default)
  - [non-critical](#non-critical)
  - [third-party-major](#third-party-major)
- [Usage](#usage)
- [Migrating from the old `seek` npm preset](#migrating-from-the-old-seek-npm-preset)
- [Contributing](https://github.com/seek-oss/renovate-config-seek/blob/master/CONTRIBUTING.md)

## Presets

### `baseline`

Extends `config:recommended`. To reduce noise, **only SEEK packages are kept up to date**
(`@seek/*`, `sku`, `braid-design-system`, and other `*seek*` packages), generating pull requests
whenever new versions are published. Commit messages follow SEEK's conventions, and lock file
maintenance is enabled.

To reintroduce standard Renovate behaviour for a specific non-SEEK package, re-enable it:

```json5
{
  extends: ['github>seek-oss/renovate-config-seek:baseline'],
  packageRules: [
    {
      matchPackageNames: ['react'],
      enabled: true,
    },
  ],
}
```

### `default`

Dependencies are selectively grouped and scheduled:

| Type                              | Grouped | Schedule                             |
| :-------------------------------- | :------ | :----------------------------------- |
| SEEK (select package versions)    | No      | Weekday, automerged                  |
| SEEK (rest)                       | No      | Weekday                              |
| Pin dependency                    | Yes     | Weekday, automerged                  |
| Go module digest update           | Yes     | Monthly                              |
| Go module version update          | No      | Monday, Friday                       |
| JavaScript dependency             | No      | Monday, Friday                       |
| JavaScript devDependency          | Yes     | Fortnightly on Tuesday               |
| JavaScript peerDependency         | Yes     | Fortnightly on Tuesday               |
| TypeScript definition             | Yes     | Fortnightly on Tuesday, automerged   |
| Buildkite plugin                  | Yes     | Fortnightly on Wednesday             |
| Docker image                      | Yes     | Fortnightly on Wednesday             |
| Lock file maintenance             | Yes     | Fortnightly on Wednesday, automerged |
| Noisy dependency (e.g. `aws-sdk`) | No      | Monthly                              |

Pull requests are tersely named:

| Type                      | Example                       |
| :------------------------ | :---------------------------- |
| Production dependency     | `fix: pino 5.12.2`            |
| Non-production dependency | `deps: npm dev dependencies`  |
| Lock file maintenance     | `deps: lock file maintenance` |

### `non-critical`

| Type                    | Grouped | Schedule                             |
| :---------------------- | :------ | :----------------------------------- |
| Gantry Buildkite plugin | No      | Weekday                              |
| \*                      | Yes     | Monday                               |
| Lock file maintenance   | Yes     | Fortnightly on Wednesday, automerged |

| Type                    | Example                         |
| :---------------------- | :------------------------------ |
| Gantry Buildkite plugin | `deps: seek-jobs/gantry v1.0.0` |
| \*                      | `fix: all dependencies`         |
| Lock file maintenance   | `deps: lock file maintenance`   |

### `third-party-major`

Like the `default` preset, but less noisy as it only monitors major updates for non-SEEK deps.
Non-major Buildkite plugin and major Docker image versions are still renovated.

## Usage

Reference in an [extends] array within [Renovate] config:

[extends]: https://renovatebot.com/docs/configuration-options/#extends

```json5
{
  extends: [
    // Required to access private SEEK packages
    'local>seek-jobs/renovate-config',

    'github>seek-oss/renovate-config-seek',
  ],
}
```

Choose a named preset with a `:preset` suffix:

```json5
{
  extends: [
    // Required to access private SEEK packages
    'local>seek-jobs/renovate-config',

    'github>seek-oss/renovate-config-seek:non-critical',
  ],
}
```

For more information, see Renovate's comprehensive documentation of its [configuration options].

[configuration options]: https://docs.renovatebot.com/configuration-options

## Migrating from the old `seek` npm preset

Earlier versions of this repo were published to npm and consumed as `extends: ['seek']`. That npm
package is no longer published. Presets are now consumed directly from GitHub:

```diff
- extends: ['seek']
+ extends: ['github>seek-oss/renovate-config-seek:baseline']
```

Consumers of the old `rynovate` repo should likewise repoint
`github>seek-oss/rynovate` → `github>seek-oss/renovate-config-seek`.

### Already extending the bare preset?

The bare `github>seek-oss/renovate-config-seek` preset now resolves to the aggressive
`default` preset, which renovates **all** dependencies. Previously it applied the low-noise,
SEEK-only behaviour that now lives in `baseline`. If you extend the bare preset and want to keep
that low-noise behaviour, pin `:baseline`:

```diff
- extends: ['github>seek-oss/renovate-config-seek']
+ extends: ['github>seek-oss/renovate-config-seek:baseline']
```

Otherwise, no change is needed and you opt into the `default` preset.

## License

MIT.
