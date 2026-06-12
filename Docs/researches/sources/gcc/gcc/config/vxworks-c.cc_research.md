# Research: sources/gcc/gcc/config/vxworks-c.cc

## Purpose
`vxworks-c.cc` provides the C-family target hook initialization for VxWorks targets. Its only behavioral customization in this file is to force a target preinclude header so front ends automatically include VxWorks predefined declarations.

## Important APIs/Data Structures
- `vxworks_c_preinclude()`: returns the literal header name `"vxworks-predef.h"`.
- `TARGET_C_PREINCLUDE`: overridden to use `vxworks_c_preinclude`.
- `struct gcc_targetcm targetcm = TARGETCM_INITIALIZER;`: installs the C-family target hooks.

## Control Flow
- During C-family target hook setup, GCC uses `targetcm`.
- When the front end asks for the target preinclude header via `TARGET_C_PREINCLUDE`, `vxworks_c_preinclude` returns `vxworks-predef.h`.
- No additional state or branching exists in this file.

## Dependencies
- C-family target hook headers: `c-family/c-target.h` and `c-family/c-target-def.h`.
- Assumes `vxworks-predef.h` exists in the include environment for VxWorks-targeted compilations.

## Integration Points
- Works alongside `vx-common.h` and architecture-specific VxWorks target headers to shape the C-family front-end environment.
- The returned preinclude header is an integration point between GCC and VxWorks system headers or compiler-provided compatibility macros.

## Risks
- If `vxworks-predef.h` is missing or inconsistent with the selected VxWorks variant, every compilation can fail early or inherit wrong predefined state.
- Because the file is minimal, any future VxWorks C-family customization added elsewhere must keep this hook ordering in mind.

## Test/Build Signals
- Build signal: the VxWorks C-family target should compile and link with `targetcm` defined here.
- Front-end signal: preprocessing tests can confirm `vxworks-predef.h` is automatically preincluded.
- Configuration signal: target variants that depend on the preinclude header should be validated end-to-end with at least one compile test.
