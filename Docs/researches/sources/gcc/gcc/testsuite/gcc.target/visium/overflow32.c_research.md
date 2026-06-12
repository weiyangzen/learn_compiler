# Research: sources/gcc/gcc/testsuite/gcc.target/visium/overflow32.c

## Purpose
This Visium test verifies lowering of signed and unsigned overflow builtins for 32-bit arithmetic. The backend should use width-matched add/sub instructions and derive overflow from the arithmetic itself without introducing separate compare instructions.

## Important APIs/Data Structures
The file includes <stdbool.h> and defines six helpers `` covering add, subtract, and negate overflow for both signed and unsigned types. Each helper delegates directly to `__builtin_add_overflow` or `__builtin_sub_overflow`.

## Control Flow
Each helper computes one arithmetic operation through a builtin and stores the result through an output pointer, returning the builtin's overflow flag as `bool`. There is no explicit branching in the source; all control decisions are implicit in how GCC lowers the overflow test.

## Dependencies
Dependencies are the builtin overflow expansion logic, `stdbool.h`, `-O2`, and the Visium backend's width-specific arithmetic patterns. The directives are `/* { dg-do compile } */`, `/* { dg-options "-O2" } */`, `/* { dg-final { scan-assembler-times "add.l" 2 } } */`, `/* { dg-final { scan-assembler-times "sub.l" 4 } } */`, `/* { dg-final { scan-assembler-not "cmp.l" } } */`.

## Integration Points
These tests connect language-level checked arithmetic to Visium instruction selection. They are valuable because overflow builtins are frequently used in low-level runtime and sanitizer-adjacent code, where extra compares would be both slower and noisier.

## Risks
The tests assume a stable strategy that uses arithmetic instructions alone. If GCC later chooses a different but still efficient lowering, or introduces compare-based materialization for edge cases, the `scan-assembler-not` rules would need review.

## Test/Build Signals
The final assembly must contain the expected number of width-specific `add` and `sub` instructions and must not contain a same-width `cmp`. The embedded checks are: /* { dg-final { scan-assembler-times "add.l" 2 } } */; /* { dg-final { scan-assembler-times "sub.l" 4 } } */; /* { dg-final { scan-assembler-not "cmp.l" } } */.
