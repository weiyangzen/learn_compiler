# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mov_rr_1.c

## Purpose
Exercises the SVE lowering path for `mov_rr_1.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O3 -msve-vector-bits=256 --save-temps`.

## Important APIs/Data Structures
- Defined entry points/helpers: `sve_copy_rr`.
- SVE intrinsics used: `sve_copy_rr`.
- Assembly operations under test: `mov` (move).
- Attributes/signals in source: `vector_size(32`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Inline asm is used to pin code generation through 2 register-bound asm operand patterns and 2 `asm volatile` barriers.
- Final `scan-assembler` directives (1 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 -msve-vector-bits=256 --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Direct ACLE intrinsic use makes the file sensitive to both frontend SVE typing and backend lowering decisions.
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Inline asm constraints intentionally pin code generation and can become fragile if register allocation or constraint handling changes.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O3 -msve-vector-bits=256 --save-temps`.
- Assembler checks: `mov` across 1 final scan directives.
