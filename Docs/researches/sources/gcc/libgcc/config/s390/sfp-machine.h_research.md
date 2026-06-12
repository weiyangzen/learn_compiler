# Research: sources/gcc/libgcc/config/s390/sfp-machine.h

## Purpose
Configures the S/390 soft-fp backend. It defines word sizes, NaN payload policy, exception bits, rounding-mode access, and endianness for software floating-point helpers.

## Important APIs/Data Structures
- Key macros/constants: _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, TI_BITS, _FP_NANFRAC_H, _FP_NANFRAC_S, _FP_NANFRAC_D, _FP_NANFRAC_Q, _FP_NANSIGN_H, _FP_NANSIGN_S, _FP_NANSIGN_D, _FP_NANSIGN_Q, _FP_KEEPNANFRACP, _FP_QNANNEGATEDP, FP_EX_INVALID, and 18 more.
- Types/data structures: int, unsigned.

## Control Flow
This file is mostly declarative: its control flow comes from the surrounding libgcc build or startup sequence that consumes these definitions.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Floating-point support is sensitive to NaN payload rules, rounding-mode plumbing, and exception propagation, making cross-platform regressions subtle.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
