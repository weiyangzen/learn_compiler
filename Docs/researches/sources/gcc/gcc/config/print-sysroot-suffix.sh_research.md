# Research: sources/gcc/gcc/config/print-sysroot-suffix.sh

## Purpose
This shell script generates a C header fragment defining `SYSROOT_SUFFIX_SPEC` from multilib configuration variables. It converts multilib directory mappings into a nested GCC driver spec that selects the correct sysroot suffix for the active option combination.

## Important APIs/Data Structures
- Inputs: `MULTILIB_OSDIRNAMES`, `MULTILIB_OPTIONS`, `MULTILIB_MATCHES`, `MULTILIB_REUSE`.
- Temporary helper scripts:
  - `print-sysroot-suffix3.sh`: resolves multilib option aliases/matches.
  - `print-sysroot-suffix2.sh`: recursively enumerates option combinations and folds identical subtrees.
- Final output:
  - `#undef SYSROOT_SUFFIX_SPEC`
  - `#define SYSROOT_SUFFIX_SPEC "..."`

## Control Flow
- The script captures four arguments, then writes helper script 3 to expand `MULTILIB_MATCHES`.
- It writes helper script 2, which recursively walks option combinations, normalizes reused mappings, rewrites them through `MULTILIB_OSDIRNAMES`, and emits a folded spec tree.
- It executes helper script 2 to compute the final suffix spec, prints the header fragment, and removes both temporary scripts.

## Dependencies
- Requires POSIX shell plus `sed`, `chmod`, and executable script support.
- Assumes GCC’s multilib variables follow the formats documented in the script comments.

## Integration Points
- Intended to generate `t-sysroot-suffix.h` or equivalent build artifacts during GCC configuration/build.
- Bridges Makefile multilib configuration into driver-spec C preprocessor fragments.

## Risks
- The algorithm relies on temporary scripts in the current working directory, so concurrent or interrupted execution could collide.
- Input parsing uses shell word-splitting and `sed`; unusual characters or whitespace in multilib variables would be fragile.
- Recursive spec folding is clever but hard to modify safely.

## Test/Build Signals
- Build-system generation of the sysroot-suffix header is the primary signal.
- Comparing generated `SYSROOT_SUFFIX_SPEC` against known multilib layouts is the best correctness test.
