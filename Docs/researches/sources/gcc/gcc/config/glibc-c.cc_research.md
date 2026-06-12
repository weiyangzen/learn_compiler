# Research: sources/gcc/gcc/config/glibc-c.cc

## Purpose
This file installs the C-family target hook that pre-includes glibc's `stdc-predef.h` on targets using glibc-like environments.

## Important APIs/Data Structures
- `glibc_c_preinclude()`: returns the literal `"stdc-predef.h"`.
- Overrides `TARGET_C_PREINCLUDE`.
- Defines `struct gcc_targetcm targetcm = TARGETCM_INITIALIZER;` to publish the hook table.

## Control Flow
- During GCC startup for C-family front ends, the target hook table is initialized from `TARGETCM_INITIALIZER`.
- Any request for the target preinclude file resolves through `TARGET_C_PREINCLUDE`, which now calls `glibc_c_preinclude()` and returns `stdc-predef.h`.

## Dependencies
- Includes `c-family/c-target.h` and `c-family/c-target-def.h` for hook definitions and the initializer macro.
- Depends on the glibc convention that `stdc-predef.h` exists and should be force-included.

## Integration Points
- Integrates with GCC's C-family preprocessing pipeline, not with a specific backend.
- Works alongside glibc-based system headers to expose predefined ISO/feature-test macros before user source is parsed.

## Risks
- The hook hardcodes a header name; non-glibc environments reusing this file must provide a compatible `stdc-predef.h`.
- Misconfiguration would affect all C-family compilations on the target by changing early predefined macro exposure.

## Test/Build Signals
- Compile-time success depends on hook-table interfaces remaining stable.
- Functional signals come from preprocessing tests that inspect predefined macros or verify that `stdc-predef.h` is force-included.
