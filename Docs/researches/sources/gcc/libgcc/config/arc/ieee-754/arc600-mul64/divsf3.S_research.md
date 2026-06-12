# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-mul64/divsf3.S

## Purpose
Provides the ARC600 mul64 implementation of `__divsf3`, the single-precision libgcc software divide helper. It uses a reciprocal lookup table plus one refinement iteration instead of digit-by-digit division.

## Important APIs/Data Structures
Exports `__divsf3` and `__divsf3_support`, embeds `.Ldivtab` and `.L7f800000`, and uses `mulu64` results through `mlo/mhi`. The routine follows the usual ARC soft-float calling convention from `../arc-ieee-754.h`.

## Control Flow
The function loads an initial reciprocal coefficient from `.Ldivtab`, handles divisor exceptional classes, computes an improved inverse, and multiplies it by the normalized dividend to get a tentative quotient. A fast rounding test returns most cases directly, while the fallback path multiplies the midpoint by the divisor to decide exact rounding for hard cases; denormals and infinities are handled via dedicated labels.

## Dependencies
Includes `../arc-ieee-754.h` and assumes the ARC600 mul64 instruction subset is available. The coefficient table is compiled into the text/data stream and conceptually matches values emitted by `divtab-arc-sf.c`.

## Integration Points
Selected by `lib1funcs.S` for ARC600 mul64 builds in place of the generic or DSP implementation. It serves compiler-generated `__divsf3` calls and must match the normal libgcc ABI exactly.

## Risks
The algorithm's correctness hinges on the exact rounding-safety heuristic before the expensive fallback, and that heuristic is encoded as magic constants on raw product bits. Because support labels are global and table/address spacing matters, code motion can break branch targets or PC-relative loads.

## Test/Build Signals
The file carries a debug comparison path against `__divsf3_c`, which documents the expected validation model. Important tests include signed-zero results, NaN propagation, subnormal divisor/dividend cases, overflow/underflow boundaries, and operand pairs that fall into the midpoint-check rounding path.
