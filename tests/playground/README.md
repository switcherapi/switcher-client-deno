# Playground

Sample use cases for manually exercising the Switcher Client.

## Setup

Remote use cases need an API key. Create a `.env` file (see `.env.template`
at the repository root, loaded via `deno task play`'s `--env-file`) with:

```
SWITCHER_API_KEY=<your-api-key>
SWITCHER_URL=<your-switcher-url>
```

## Usage

Run from the repository root:

```
deno task play -u <use_case> [--once | --loop]
deno task play --list
```

| Option | Description |
| --- | --- |
| `-u`, `--use-case` | Use case to run (required unless `--list`) |
| `--list` | List available use cases with descriptions |
| `--once` | Run once and exit |
| `--loop` | Keep running until interrupted (Ctrl+C) |

`--once` and `--loop` are mutually exclusive. Without either, every use case
loops until interrupted (Ctrl+C), except `ucSnapshotUpdate`, `ucAsyncCall`
and `ucBypasser`, which run to completion naturally regardless of the flag.

## Use cases

```
# Check Switcher using a local snapshot file
deno task play -u ucLocal

# Check Switcher using remote API
deno task play -u ucSimpleApiCall

# Check Switcher using a local snapshot loaded from remote API
deno task play -u ucSimpleApiCallLocal

# Check Switcher using remote API with throttle
deno task play -u ucThrottledApiCall

# Check if a snapshot update is available
deno task play -u ucSnapshotUpdate

# Demonstrate sync and async isItOnBool usage
deno task play -u ucAsyncCall

# Demonstrate Client.assume/forget bypasser usage
deno task play -u ucBypasser

# Watch snapshot file for changes while polling remotely
deno task play -u ucWatchSnapshot

# Watch snapshot file for changes configured via context options
deno task play -u ucWatchSnapshotContextOptions

# Auto update snapshot in the background while polling
deno task play -u ucSnapshotAutoUpdate
```

Append `--once` or `--loop` to any of them to override the default.

## Adding a use case

Define an `async function ucName(once = false) { ... }` in `index.ts`, set
`ucName.description = '...'` right after it, and add it to the registry
returned by `getUseCases()`. For scenarios that poll the switcher on an
interval, call `monitorRun(switcher, { once })` from `util.ts` so `--once`
stops after a single iteration. To make a use case run once by default, add
its name to `ONCE_BY_DEFAULT`.
