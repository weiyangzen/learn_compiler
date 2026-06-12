# Research: sources/gcc/libgcc/config/rs6000/sfp-machine.h

## Purpose
Configures the soft-fp backend for rs6000/PowerPC builds. It selects 32-bit versus 64-bit emulation words, defines NaN/rounding/exception behavior, and provides target glue that soft-fp arithmetic sources consume.

## Important APIs/Data Structures
- Key macros/constants: _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, TI_BITS, CMPtype, _FP_MUL_MEAT_S, _FP_MUL_MEAT_D, _FP_MUL_MEAT_Q, _FP_DIV_MEAT_S, _FP_DIV_MEAT_D, _FP_DIV_MEAT_Q, _FP_NANFRAC_S, _FP_NANFRAC_D, _FP_NANFRAC_Q, _FP_NANSIGN_S, and 28 more.
- Types/data structures: int, unsigned.
- External helper dependencies declared here: __attribute__.

## Control Flow
This file is mostly declarative: its control flow comes from the surrounding libgcc build or startup sequence that consumes these definitions.

## Dependencies
- External symbols/helpers: __attribute__.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Floating-point support is sensitive to NaN payload rules, rounding-mode plumbing, and exception propagation, making cross-platform regressions subtle.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
