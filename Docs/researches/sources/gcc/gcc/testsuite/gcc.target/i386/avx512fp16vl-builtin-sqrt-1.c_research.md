# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16vl-builtin-sqrt-1.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises builtin-driven lowering around `__builtin_sqrtf16`.

## Important APIs/Data Structures
- GCC builtin entry points are explicit in the source: `__builtin_sqrtf16`.

## Control Flow
- Named control points are `f1`, `f2`.
- Explicit control flow appears as 2 loop(s), typically to emulate per-lane behavior, apply mask semantics, or verify results.

## Dependencies
- Compilation depends on `-Ofast -mavx512fp16 -mavx512vl` so the intended ISA subset, optimization pipeline, and any dump generation are active.

## Integration Points
- DejaGnu integration includes 2 assembler scan assertion(s), tying source constructs to exact backend mnemonics, masks, or register widths.
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- Builtin-based expressions connect generic folding or vectorization with target-specific codegen without depending on the Intel intrinsic layer.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Floating-point corner cases remain important here, especially NaNs, signed zero, infinities, denormals, and immediate-controlled rounding behavior.

## Test/Build Signals
- Mode directive: `dg-do compile`.
- Build options: `dg-options "-Ofast -mavx512fp16 -mavx512vl"`.
- Assembler scan signals: `dg-final { scan-assembler-times "vsqrtph\[^\n\r\]*xmm\[0-9\]" 1 }`; `dg-final { scan-assembler-times "vsqrtph\[^\n\r\]*ymm\[0-9\]" 1 }`.
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
