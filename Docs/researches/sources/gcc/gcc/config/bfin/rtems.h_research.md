# Research: sources/gcc/gcc/config/bfin/rtems.h

## Purpose
This header provides the RTEMS-specific OS preprocessor builtins for the Blackfin target. It is intentionally narrow and only adds the RTEMS identity layer on top of the generic Blackfin configuration.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__` and asserts `system=rtems`.

## Control Flow
- During preprocessing, GCC invokes `TARGET_OS_CPP_BUILTINS()` for the target configuration.
- The macro emits RTEMS-specific predefined macros before user code is parsed.

## Dependencies
- Uses generic GCC preprocessor helpers `builtin_define` and `builtin_assert`.
- Assumes the rest of the Blackfin environment is supplied by `bfin.h` and RTEMS base headers elsewhere.

## Integration Points
- Layered as an OS-specific override for Blackfin RTEMS targets.
- Influences conditional compilation in RTEMS-aware source code without changing ABI or code generation rules directly.

## Risks
- The file is simple, but incorrect builtin names would break OS-detection logic across RTEMS codebases.
- Because it only covers preprocessor state, missing broader RTEMS ABI overrides must come from elsewhere; this file alone is not sufficient for full target definition.

## Test/Build Signals
- Preprocessor tests should verify `__rtems__` and `system=rtems` are visible for Blackfin RTEMS compilations.
- Integration tests should confirm that adding this header does not unintentionally override unrelated Blackfin target behavior.
