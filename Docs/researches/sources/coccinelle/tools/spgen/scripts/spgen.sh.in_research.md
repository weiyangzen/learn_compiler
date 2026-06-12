# Research: sources/coccinelle/tools/spgen/scripts/spgen.sh.in

## Purpose
Installed launcher script template that finds the built `spgen` executable under the configured library prefix and `exec`s it.

## Important APIs/Data Structures
- Autoconf-substituted variables `@prefix@` and `@libdir@`
- Runtime selection between `spgen` and `spgen.opt`

## Control Flow
The script computes `LIBDIR`, checks for bytecode then native binaries, reports an error on stderr if neither exists, and otherwise replaces itself with the chosen executable.

## Dependencies
Depends on configure-time substitution and the installation layout under `$libdir/coccinelle/spgen`.

## Integration Points
This is the user-facing shell entry point after installation.

## Risks
Hardcodes lookup paths relative to the configured installation prefix; mismatched packaging or partial installs will make the wrapper fail.

## Test/Build Signals
Success is reaching `exec "$LIBDIR/$TARGET" "$@"`. Failure prints “Unable to find spgen executable.”
