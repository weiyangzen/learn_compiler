# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vect-pragma-target-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/vect-pragma-target-2.c` is a vectorization/codegen regression for x86. It arranges loop or vector expressions so the vectorizer and backend should converge on a particular SIMD instruction sequence, then checks the final assembler for that signature.

## Important APIs/Data Structures
- Main interfaces are the local test helpers plus headers `vect-pragma-target-1.c`.

## Control Flow
The dominant control flow is a compact loop or straight-line vector expression chosen to expose one vectorizer decision point. GCC is expected to recognize the pattern, choose a profitable SIMD form, and then emit the target instruction sequence requested by the assembler scans.

## Dependencies
- Direct compile options: `"-O0 -mno-sse3 -mtune=generic"`.
- Headers used to expose target APIs or harness helpers: `vect-pragma-target-1.c`.

## Integration Points
This file sits on the boundary between the tree vectorizer, loop unrolling or epilogue handling, target cost modeling, and x86 SIMD pattern recognition. The test will fail if any of those layers stop recognizing the source pattern or choose a different lowering that breaks the expected assembler signature.

## Risks
- Assembler scans are brittle against harmless mnemonic aliases, operand-order changes in emitted text, register allocation differences, or updated pretty-printing that preserves semantics.

## Test/Build Signals
- `dg-do`: `compile { target { i?86-*-* x86_64-*-* } }`.
- `dg-options`: `"-O0 -mno-sse3 -mtune=generic"`.
- `dg-final` and related checks: 3 parsed directives; 0 raw assembler scans; 3 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
- Representative matcher tokens: `paddd.+xmm\[0-9]+, vfmadd132ps.+ymm\[0-9]+, vpaddw.+zmm\[0-9]+`.
