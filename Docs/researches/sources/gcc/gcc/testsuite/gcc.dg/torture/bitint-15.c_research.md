# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-15.c

## Purpose
- Verifies cross-width assignments and arithmetic between signed and unsigned `_BitInt` arrays.
- Checks that mixed-width moves, comparisons, and shifts preserve value semantics across 135/171/192-bit and 522/547/575-bit groups.

## Important APIs/Data Structures
- `test135_171_192(...)`
- `test522_547_575(...)`
- Six parallel arrays per test represent signed and unsigned views at related widths.
- `main` embeds expected post-call values directly in the trailing array slots.

## Control Flow
- Each helper copies values across arrays, performs mixed-width additions and subtractions, then emits comparison and shift results.
- `main` populates arrays, invokes one helper for each width family, and checks that slots `5..9` match the precomputed reference values stored at `10..14`.
- Any mismatch aborts.

## Dependencies
- C23 `_BitInt` support with width guards at 192 and 575 bits.
- `noipa` keeps the helper bodies observable to the backend.

## Integration Points
- Fits the GCC torture suite pattern of table-driven runtime verification.
- Targets conversions between adjacent `_BitInt` widths, including signed-to-unsigned reinterpretation through explicit casts.

## Risks
- Mixed signedness arithmetic can fail if extension or truncation is mishandled.
- Left and right shifts use values cast to wider types, which can expose lowering bugs in mode changes.
- Comparison results are stored into wide integer slots, so boolean materialization must be correct.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Compiles in `-std=c23 -pedantic-errors`.
- Expensive-run guards skip selected optimization and LTO combinations unless enabled.
