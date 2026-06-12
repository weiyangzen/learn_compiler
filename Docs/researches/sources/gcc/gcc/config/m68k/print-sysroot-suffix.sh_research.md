# Research: sources/gcc/gcc/config/m68k/print-sysroot-suffix.sh

## Purpose
`print-sysroot-suffix.sh` is a build-time helper script that derives a `SYSROOT_SUFFIX_SPEC` definition for m68k multilib layouts. Given a sysroot path plus multilib option metadata, it emits preprocessor lines that tell GCC which sysroot subdirectory to use for compatible command-line option combinations.

## Important APIs/Data Structures
- Inputs are positional shell arguments:
  - `$1`: target sysroot
  - `$2`: `MULTILIB_MATCHES`
  - `$3`: `MULTILIB_OPTIONS`
- Working variables:
  - `substs`: a synthesized list of `sed` substitution commands used to map canonical options to `%{...}` spec patterns.
  - `spec`: the final concatenated `SYSROOT_SUFFIX_SPEC` body.
  - `subspec`, `option`, `combo`, `canonical`, `alias`, and `dir`: loop-local construction variables.
- External tools used are `tr`, `sed`, `test`, `echo`, and the shell itself.

## Control Flow
- The script begins with `set -e`, so any failing command aborts the script.
- It normalizes each multilib option by replacing `/` separators with spaces, then appends a no-op `sed` rule for each option into `substs`.
- It processes each `MULTILIB_MATCHES` entry, converts `?` back to `=`, and edits the existing `sed` script so canonical options expand to `alias|canonical`-style spec alternatives.
- For each space-separated multilib combination in `MULTILIB_OPTIONS`, it:
  - splits the combination into individual options,
  - derives a directory name by stripping `cpu=` when present,
  - checks whether that directory exists under the sysroot,
  - appends `%{pattern:/dir}` fragments for the options that have real directories.
- If at least one fragment was found, it prints:
  - `#undef SYSROOT_SUFFIX_SPEC`
  - `#define SYSROOT_SUFFIX_SPEC "<computed spec>"`

## Dependencies
- Requires a POSIX-like `/bin/sh` environment and standard text utilities.
- Depends on the build system to pass `MULTILIB_MATCHES` and `MULTILIB_OPTIONS` using the encoding this script expects, especially `?` as a stand-in for `=`.
- Depends on the actual sysroot directory tree existing at script execution time, because the emitted spec is filtered by `test -d "$sysroot/$dir"`.

## Integration Points
- This script is part of GCC's multilib configuration pipeline rather than runtime code generation.
- Its output is C-preprocessor-style text meant to be consumed by later build steps that assemble target configuration headers/spec strings.
- The generated `SYSROOT_SUFFIX_SPEC` influences how the installed compiler chooses library/sysroot subdirectories from user-provided target options.

## Risks
- The script builds `sed` commands into a string and then runs them through `eval sed $substs`, which makes correctness sensitive to quoting and unusual option characters.
- Directory selection is existence-based. Missing sysroot directories silently suppress suffix generation for those options, which can hide incomplete sysroot installations behind seemingly valid compiler behavior.
- The `cpu=` stripping rule is intentionally narrow; if other option families encode directory names differently, this script would need synchronized changes.
- Because the output is a spec string rather than a direct path decision, malformed pattern generation may only fail later when the compiler interprets the spec.

## Test/Build Signals
- `set -e` is the main built-in safety signal: script failures stop the build step instead of continuing with partial output.
- The script prints nothing when no valid suffixes are found, so callers must tolerate an empty-output case intentionally.
- The comments clearly document the argument contract and output format, which is important because the script's consumers are build rules rather than humans.
- There are no inline tests; validation depends on running the script against representative sysroots and confirming that the generated `SYSROOT_SUFFIX_SPEC` matches the available multilib directories.
