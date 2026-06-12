# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/rotl-with-vrotr-d.c

## Purpose
This wrapper checks the same rotate-left recognition as the other `rotl-with-vrotr-*` files, but for 64-bit lanes. It verifies LSX emits `vrotr.d` and `vneg.d` when the shared rotate idiom is instantiated with `long long`.

## Important APIs/Data Structures
The file sets `TYPE long long` and includes `rotl-with-vrotr-w.c`. The resulting code uses vector type `V` from the included file, while the relevant DejaGNU checks are for `vrotr.d` and `vneg.d`.

## Control Flow
Control flow comes entirely from the included implementation: one direct rotate expression and one loop over vector lanes. This wrapper only chooses the lane width and the expected mnemonics.

## Dependencies
The file depends on the shared implementation file and on the testsuite harness. Compilation uses `-O2 -mlsx -fno-vect-cost-model`.

## Integration Points
This test ensures the rotate idiom still matches when widened to 64-bit elements, which can exercise different backend patterns than 8-, 16-, or 32-bit variants. It is part of a width matrix built through include-time specialization.

## Risks
A correct but different rotate lowering strategy would fail the text scan. As with the other wrappers, maintenance is coupled to the shared included file.

## Test/Build Signals
The pass signal is compile-time assembly inspection: two `vrotr.d` instructions and one `vneg.d` instruction must be present.
