# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-abs-copysign-1.c

## Purpose
- This is a compile-only regression test that validates GCC lowering by inspecting emitted code or dumps rather than executing the program.
- It exercises builtin-driven lowering around `__builtin_copysign` and `__builtin_fabsf`.

## Important APIs/Data Structures
- GCC builtin entry points are explicit in the source: `__builtin_copysign`, `__builtin_copysignf`, `__builtin_fabs`, `__builtin_fabsf`.

## Control Flow
- Named control points are `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.
- The body is mostly straight-line: construct operands, invoke intrinsics or builtins, and rely on post-compile scans or direct comparisons for validation.

## Dependencies
- Compilation depends on `-Ofast -mavx512vl -mno-avx512dq` so the intended ISA subset, optimization pipeline, and any dump generation are active.

## Integration Points
- DejaGnu integration includes 6 assembler scan assertion(s), tying source constructs to exact backend mnemonics, masks, or register widths.
- For compile mode, success is determined after compilation by scan directives, so the integration boundary is the produced assembly or dump file.
- Builtin-based expressions connect generic folding or vectorization with target-specific codegen without depending on the Intel intrinsic layer.

## Risks
- Assembler and dump regexes are brittle: harmless changes in mnemonic choice, operand order, register allocation, or comment formatting can break the test.
- The test is optimization-sensitive, so valid canonicalization or combine changes can alter the expected code shape without a functional bug.
- Floating-point corner cases remain important here, especially NaNs, signed zero, infinities, denormals, and immediate-controlled rounding behavior.

## Test/Build Signals
- Mode directive: `dg-do compile { target { ! ia32 } }`.
- Build options: `dg-options "-Ofast -mavx512vl -mno-avx512dq"`.
- Assembler scan signals: `dg-final { scan-assembler "vpandd\[^\n\r\]*xmm16" }`; `dg-final { scan-assembler "vpternlogd\[^\n\r\]*xmm16" }`; `dg-final { scan-assembler "vpxord\[^\n\r\]*xmm16" }`; `dg-final { scan-assembler "vpandq\[^\n\r\]*xmm18" }`; `dg-final { scan-assembler "vpternlogq\[^\n\r\]*xmm18" }`; plus 1 more assembler scan(s).
- Compile-mode success requires the source to compile cleanly and satisfy every final scan directive against the generated assembly or dumps.
