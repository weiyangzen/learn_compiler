# Research: sources/flex/autogen.sh

## Purpose
This bootstrap script regenerates the flex build system from Autotools sources. It selects a working libtool bootstrap command, ensures a placeholder `ChangeLog` exists, then runs `libtoolize` and `autoreconf`.

## Important APIs/data structures
- Environment override: `LIBTOOLIZE`.
- Fallback probe order: `libtoolize`, then `glibtoolize`.
- Final bootstrap commands: `$LIBTOOLIZE --install --force` and `autoreconf --install --force`.

## Control flow
- If `LIBTOOLIZE` is unset, the script searches for a usable libtoolize binary.
- It validates the chosen binary with `--version`.
- If `ChangeLog` is missing, it creates an empty file to satisfy Automake expectations.
- It then installs libtool support files and regenerates the full configure/build machinery.

## Dependencies
- Depends on shell, libtoolize/glibtoolize, and `autoreconf`.
- Assumes the tree contains the Autoconf/Automake metadata referenced by `configure.ac`.

## Integration points
- Used directly by CI in `build.yml` and `nightly.yml`.
- Prepares the generated files required before `./configure`.

## Risks
- Bootstrap reproducibility depends on host tool versions.
- macOS compatibility relies on `glibtoolize` fallback remaining valid.
- It exits hard on tool discovery failures, so developers need the full bootstrap stack installed.

## Test/build signals
- The script’s presence and use in CI show the repository expects regeneration from source, not only building from prepacked tarballs.
- Placeholder `ChangeLog` logic indicates a known Automake bootstrap sensitivity is intentionally handled here.
