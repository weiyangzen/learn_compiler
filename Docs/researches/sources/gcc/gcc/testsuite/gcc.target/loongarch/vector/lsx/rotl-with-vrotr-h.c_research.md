# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/rotl-with-vrotr-h.c

## Purpose
This file checks LSX recognition of 16-bit vector rotate-left idioms. It reuses the generic rotate implementation and asserts that the backend emits halfword rotate-right and negate operations.

## Important APIs/Data Structures
The wrapper defines `TYPE short` and includes `rotl-with-vrotr-w.c`. The key harness expectations are two `vrotr.h` occurrences and one `vneg.h`.

## Control Flow
Executable control flow is inherited from the included file's `test` and `test2` functions. The wrapper only changes the element type and therefore the expected instruction suffixes.

## Dependencies
The file depends on the included generic rotate body and on DejaGNU's assembler scanning. It is compiled with `-O2 -mlsx -fno-vect-cost-model`.

## Integration Points
This test covers the mid-width variant of the rotate idiom optimization, helping ensure the backend does not regress for halfword lanes while still passing for bytes or words. It also confirms the testsuite's macro-inclusion strategy stays valid across widths.

## Risks
As an include wrapper, it inherits any maintenance issues from `rotl-with-vrotr-w.c`. The textual mnemonic scan is strict and may reject harmless backend rewrites.

## Test/Build Signals
The compile-only signal is the presence of two `vrotr.h` instructions and one `vneg.h` instruction in the assembly output.
