# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-ftint-no-inexact.c

## Purpose
This option-variant test checks float-to-integer builtin lowering under `-fno-fp-int-builtin-inexact`. It ensures GCC avoids LASX/LSX conversion instructions whose exception behavior would be too strong for the selected semantics.

## Important APIs/Data Structures
- Includes `vect-ftint.c` to obtain the actual conversion loops.
- Uses positive and negative assembly checks around `vftintr*` and `xvftintr*` instructions plus fallback library calls.

## Control Flow
- The included conversion functions are compiled under the no-inexact option.
- Expected behavior shifts from direct instructions to library calls for some operations, while plain `rint`-style conversions may still use allowed instructions.

## Dependencies
- Same-directory include `vect-ftint.c`.
- LASX compile flags including `-fno-fp-int-builtin-inexact`.

## Integration Points
- Semantic option companion to `vect-ftint.c`.
- Focuses on correctness of builtin lowering policy, not raw vectorization ability.

## Risks
- Some local checks appear unusual, such as the nearbyint/rint comment paired with `floor` PLT scans; this suggests the file is tightly regression-driven and not purely documentary.
- As with the frint pair, policy or naming changes can make the test fragile.

## Test/Build Signals
- Negative checks for `vftintrp/m/ne` and `xvftintrp/m/ne` where inexact must be avoided.
- Positive checks for allowed `vftint`/`xvftint` instructions and several PLT calls.
- Compile-only.
