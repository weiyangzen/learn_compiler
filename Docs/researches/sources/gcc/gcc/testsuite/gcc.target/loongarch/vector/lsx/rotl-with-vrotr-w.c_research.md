# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/rotl-with-vrotr-w.c

## Purpose
This is the shared implementation body for the `rotl-with-vrotr-*` tests and also serves directly as the 32-bit-lane variant. It verifies that GCC recognizes rotate-left idioms written as `(a << x) | (a >> (bits - x))` and lowers them through LSX rotate-right instructions.

## Important APIs/Data Structures
The file defines configurable macros `VLEN` and `TYPE`, then constructs vector type `V` as `typedef unsigned TYPE V __attribute__ ((vector_size (VLEN)));`. Globals `a`, `b`, and `c` hold vector operands, while `test` and `test2` express scalar-count and lane-varying rotate idioms.

## Control Flow
`test` performs one vector rotate with a scalar shift count. `test2` loops over vector lanes and applies the same rotate identity per element using the corresponding lane of `b` as the shift amount.

## Dependencies
The file is self-contained and relies on vector language extensions plus the testsuite harness. It is compiled with `-O2 -mlsx -fno-vect-cost-model`, and the default direct expectations are two `vrotr.w` and one `vneg.w`.

## Integration Points
This file exercises pattern recognition in the middle end and target combine logic in the LSX backend. Because three sibling files include it with different `TYPE` definitions, it functions as both executable test body and reusable template.

## Risks
The rotate idiom is expressed algebraically, so changes in optimization passes could disrupt recognition even if the backend remains capable of emitting rotates. The file's reuse via textual inclusion also means edits affect four tests at once.

## Test/Build Signals
For the direct 32-bit build, the assembly must contain exactly two `vrotr.w` instructions and one `vneg.w`. Included variants override the type and expected mnemonic suffix.
