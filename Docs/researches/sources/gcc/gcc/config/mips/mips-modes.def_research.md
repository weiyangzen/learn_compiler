# Research: sources/gcc/gcc/config/mips/mips-modes.def

## Purpose
This definition file adds MIPS-specific machine modes, especially vector modes, paired-single comparison modes, and specialized condition-code modes.

## Important APIs/Data Structures
- Defines `TF` as a 16-byte `ieee_quad_format` floating mode.
- Declares vector mode families for 4-, 8-, 16-, and 32-byte integer/floating vectors.
- Adds double-sized vector modes used by `vec_concat`.
- Defines fractional/accum vector modes.
- Defines `CCV2`, `CCV4`, `CCDSP`, `CCE`, and `CCF`, including custom size/alignment adjustments for `CCV2` and `CCV4`.

## Control Flow
The file is consumed by GCC mode-generation machinery. Each macro invocation contributes to the generated machine-mode tables used later by the MIPS backend and generic compiler subsystems.

## Dependencies
- Depends on GCC's mode-definition generator and mode macros such as `FLOAT_MODE`, `VECTOR_MODES`, `VECTOR_MODE`, `CC_MODE`, `ADJUST_BYTESIZE`, and `ADJUST_ALIGNMENT`.

## Integration Points
- Supplies backend-visible modes used by MIPS scalar, vector, DSP, and floating-point code-generation paths.

## Risks
- Machine modes are foundational. Wrong sizes, alignments, or mode families would ripple into register allocation, builtin typing, and instruction selection.
- Specialized CC modes must match the expectations of patterns and compare instructions.

## Test/Build Signals
Signals include successful mode generation/compilation and code-generation tests that exercise MIPS vector, paired-single, DSP, and quad-precision paths.
