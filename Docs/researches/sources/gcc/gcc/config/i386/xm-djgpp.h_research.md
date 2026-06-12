# Research: sources/gcc/gcc/config/i386/xm-djgpp.h

## Purpose
This host configuration header adapts GCC to the DJGPP DOS environment. It overrides path conventions, startup-file locations, host initialization, and environment validation that generic Unix host logic would get wrong.

## Important APIs/Data Structures
- Path and tool-location macros: `PATH_SEPARATOR`, `HOST_EXECUTABLE_SUFFIX`, `NATIVE_SYSTEM_HEADER_DIR`, `MD_EXEC_PREFIX`, `STANDARD_STARTFILE_PREFIX_1`.
- Host hooks implemented as macros: `COLLECT2_HOST_INITIALIZATION`, `GCC_DRIVER_HOST_INITIALIZATION`, `UPDATE_PATH_HOST_CANONICALIZE`, and `XREF_FILE_NAME`.
- Environment/data dependencies include `DJDIR`, `DJGPP`, `_fixpath`, `fatal_error`, and DJGPP-specific `__system_flags`.

## Control Flow
The macros embed real host-side control flow. Driver initialization checks environment variables, diagnoses missing or corrupt DJGPP setup, and aborts early with `fatal_error`. Path canonicalization rewrites `/dev/env/...` forms at runtime, and xref-file naming rewrites extensions to `.gxref`.

## Dependencies
This file depends on DJGPP runtime headers and GCC driver infrastructure. It assumes DOS path semantics, DJGPP environment conventions, and host-side helpers like `basename`, `access`, `xstrdup`, and `UNKNOWN_LOCATION`.

## Integration Points
It plugs into GCC's host driver, collect2, and prefix/path logic. Tool search paths, startup file lookup, include search roots, and path normalization all inherit behavior from these macros.

## Risks
Several macros are nontrivial and easy to break: the environment-validation logic must diagnose the right failure mode, `UPDATE_PATH_HOST_CANONICALIZE` deliberately leaks/replaces strings, and the duplicated `STANDARD_STARTFILE_PREFIX_1` assignment is a fragile override pattern. Any mismatch here causes confusing host-side file lookup failures.

## Test/Build Signals
The strongest signals are host-startup behavior and driver diagnostics rather than target codegen. Successful builds require correct `.exe` tool lookup, correct `/dev/env/DJDIR` expansion, and early failure when DJGPP environment variables are missing or invalid.
