# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/load_scalar_offset_1.c

## Purpose
Checks scalar-indexed addressing for SVE loads built from vector-typed memory references tied to explicit index registers. The active DejaGNU mode is `assemble`. Compilation is driven with `-O3 -msve-vector-bits=256 --save-temps`.

## Important APIs/Data Structures
- Defined entry points/helpers: `sve_load_64_u_lsl`, `sve_load_64_s_lsl`, `sve_load_32_u_lsl`, `sve_load_32_s_lsl`, `sve_load_16_z_lsl`, `sve_load_16_s_lsl`, `sve_load_8_z`, `sve_load_8_s`.
- SVE intrinsics used: `sve_load_64_u_lsl`, `sve_load_64_s_lsl`, `sve_load_32_u_lsl`, `sve_load_32_s_lsl`, `sve_load_16_z_lsl`, `sve_load_16_s_lsl`, `sve_load_8_z`, `sve_load_8_s`.
- Assembly operations under test: `ld1d` (doubleword SVE load), `ld1w` (word SVE load), `ld1h` (halfword SVE load), `ld1b` (byte SVE load).

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Inline asm is used to pin code generation through 8 register-bound asm operand patterns and 16 `asm volatile` barriers.
- Final `scan-assembler` directives (4 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<stdint.h>`.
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
- Assembler checks: `ld1d`, `ld1w`, `ld1h`, `ld1b` across 4 final scan directives.
