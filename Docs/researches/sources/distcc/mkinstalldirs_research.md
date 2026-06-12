# Research: sources/distcc/mkinstalldirs

## Purpose
`mkinstalldirs` is a small shell utility that creates one or more directory hierarchies one path component at a time. In older build/install flows it serves as a portable replacement for `mkdir -p`.

## Important APIs/Data Structures
- Global shell state:
  - `errstatus` accumulates the last non-zero `mkdir` failure code seen.
  - `pathcomp` tracks the progressively built path prefix for each target argument.
  - `lasterr` captures the exit status from a failed `mkdir`.
- It relies on a `sed` transformation to split each input path into shell words while preserving an initial `/`.

## Control Flow
- The script initializes `errstatus=0` and iterates over every positional argument (`for file`).
- For each path, it runs a `sed` rewrite that converts slash-separated components into a shell word list, then rebinds positional parameters with `set fnord ...` and drops the sentinel via `shift`.
- A nested `for d` loop appends each component into `pathcomp`. If the accumulating path begins with `-`, the script prefixes `./` to avoid `mkdir` misinterpreting it as an option.
- For every missing directory, it prints `mkdir <path>`, attempts to create it, and updates `errstatus` if creation still failed after the command.
- After all requested paths are processed, the script exits with `errstatus`.

## Dependencies
- Requires a POSIX-ish `/bin/sh`, `sed`, `echo`, `test`, and `mkdir`.
- Does not depend on distcc-specific code; it is a generic build helper.

## Integration Points
- Historically such scripts are invoked from generated `Makefile`s or install targets when the build system needs to ensure destination directory trees exist before copying files.
- Its printed `mkdir ...` lines act as lightweight trace output during installation logs.

## Risks
- Path parsing depends on shell word splitting and a specific `sed` transformation, so unusual pathnames containing whitespace or shell-special characters are not handled robustly.
- The script creates directories incrementally rather than atomically; partially created trees can remain after a failure.
- On modern systems `mkdir -p` is simpler and more reliable, so keeping this script around mainly serves compatibility with older environments and build recipes.

## Test/Build Signals
- Install or packaging steps that invoke this script should show a sequence of `mkdir ...` lines and exit `0` when directory creation succeeds.
- A non-zero exit code indicates that at least one target directory could not be created, which should be treated as a hard install/build failure.
