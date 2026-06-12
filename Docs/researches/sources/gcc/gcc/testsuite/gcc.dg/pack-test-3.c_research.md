# Research: sources/gcc/gcc/testsuite/gcc.dg/pack-test-3.c

## Purpose
Distinguishes valid packed struct definitions from ignored packed attributes placed only on typedef names.

## Important APIs/Data Structures
- Types/classes: `can`, `u1`, `p1`, `__attribute__`, `p2`, `p3`.
- Key callable symbols: `__attribute__`.

## Control Flow
The file drives layout checking mostly at compile time through array-size assertions, repeated includes, or attribute placement rather than through large runtime logic.

## Dependencies
- The file depends mostly on the DejaGNU harness and whatever front-end defaults apply to the selected language mode.

## Integration Points
- Integration point: front-end layout rules for `packed`, `aligned`, bit-fields, VLAs, and `#pragma pack`.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- Layout-sensitive expectations can vary across ABIs if target gating is wrong, especially around bit-fields, alignment defaults, and packing pragmas.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 3 warnings.
