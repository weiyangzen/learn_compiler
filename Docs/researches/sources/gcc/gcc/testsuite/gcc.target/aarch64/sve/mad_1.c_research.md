# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/mad_1.c

## Purpose
Exercises the SVE lowering path for `mad_1.c` and validates the expected instruction selection or ABI behavior. The active DejaGNU mode is `assemble`. Compilation is driven with `-O3 -msve-vector-bits=256 --save-temps`.

## Important APIs/Data Structures
- Macros: `DO_OP`.
- Assembly operations under test: `mad` (multiply-add style combine).
- Attributes/signals in source: `vector_size(32`.

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Inline asm is used to pin code generation through 3 register-bound asm operand patterns and 2 `asm volatile` barriers.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
- Backend/driver dependency: the test assumes GCC honors the AArch64/SVE-sensitive options `-O3 -msve-vector-bits=256 --save-temps`.
- Target gating: `aarch64_asm_sve_ok`.

## Integration Points
- Assembler regexes are the final integration point with DejaGNU; they encode the contract between middle-end vectorization decisions and AArch64 code generation.

## Risks
- The expectations are width-sensitive, so fixed-length SVE backend changes can break the test even if scalable behavior remains correct.
- Inline asm constraints intentionally pin code generation and can become fragile if register allocation or constraint handling changes.

## Test/Build Signals
- Mode: `assemble`.
- Options: `-O3 -msve-vector-bits=256 --save-temps`.
- Assembler checks: `mad` across 4 final scan directives.
