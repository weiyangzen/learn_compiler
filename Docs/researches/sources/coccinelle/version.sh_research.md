# Research: sources/coccinelle/version.sh

## Purpose
`version.sh` prints the project version string, optionally extended with local version metadata when building a non-release tree.

## Important APIs/Data Structures
- Reads `./version`.
- Checks environment variable `MAKE_COCCI_RELEASE`.
- Invokes `./scripts/setlocalversion` and strips trailing newlines with `tr -d '\n'`.

## Control Flow
The script prints the contents of `./version` without a newline. If `MAKE_COCCI_RELEASE` is unset or empty, it appends the output of `./scripts/setlocalversion`, also newline-stripped.

## Dependencies
- POSIX shell.
- `tr`.
- Repository-local files `version` and `scripts/setlocalversion`.

## Integration Points
- Intended for build/version stamping logic that needs a single-line version string.
- The `MAKE_COCCI_RELEASE` gate separates reproducible release output from development builds with local suffixes.

## Risks
- Assumes execution from the repository root because paths are relative.
- Missing `version` or `scripts/setlocalversion` fails at runtime.

## Test/Build Signals
The main signal is whether a release build gets a plain version and a development build gets a suffix. There are no inline tests; build systems using this script would expose breakage immediately through malformed version strings.
