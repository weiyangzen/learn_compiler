# Chunk Research: chunk_2b4b37bc4ce4_0001

Source path: `sources/valgrind/none/tests/mips32/msa_arithmetic.c`
Line range: 1-5495

## Scope

This chunk contains the beginning of a generated-style Valgrind MIPS32 MSA arithmetic test program. It defines shared vector input/output storage, three inline-assembly test macros, opens `main`, gates the test stream behind `#if defined(__mips_msa)`, and emits most of the arithmetic instruction test matrix through line 5495. The chunk ends before the file closes `main` and before later immediate-test blocks finish.

## APIs and Entry Points

- `int main(int argc, char **argv)` starts at line 92. `argc` and `argv` are unused in this chunk.
- `data[32]` is a global table of 32 `unsigned long long` words, treated as sixteen 128-bit MSA vector test operands by pairs of 64-bit words. The values include all-zero, all-one, high-bit, byte/halfword boundary, ordered byte, mixed positive/negative, and patterned constants.
- `out[2]` is a global 128-bit output buffer represented as two `unsigned long long` words.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` is the main vector-vector harness. It loads two 128-bit operands from `data`, executes a three-register MSA instruction, stores the destination vector to `out`, then prints the instruction, destination register, result, and both source vectors.
- `TEST_BIT(instruction, offset, WD, WS, n)` is used for saturation instructions taking a bit-width immediate. It loads one 128-bit operand, executes `instruction WD, WS, n`, stores the result, and prints result plus source.
- `TEST_I5(instruction, offset, WD, WS, imm)` is used for immediate-form arithmetic/min/max instructions with signed or unsigned immediate arguments. It has the same shape as `TEST_BIT` but prints `imm`.

## Control Flow

- Lines 1-22 establish static process-wide state.
- Lines 24-90 define the harness macros. Each macro expands to a standalone block containing one volatile inline assembly sequence followed by one `printf`.
- `main` starts at line 92. The large test stream begins only under `#if defined(__mips_msa)` at line 93.
- There are no loops or helper calls in this chunk. Control flow is a linear sequence of macro invocations. Each invocation performs:
  1. Move the base address of `data` into `$t0`.
  2. Load the destination register with a vector from `data`.
  3. Invert the destination bytes with `xori.b ..., 0xff` as a pre-write sentinel.
  4. Load source register(s) from `data`.
  5. Execute the requested MSA arithmetic instruction.
  6. Move the base address of `out` into `$t0`.
  7. Store the destination vector to `out`.
  8. Print the observed result and input vectors.
- The chunk ends at line 5495 inside the `TEST_I5("mini_s.w", ...)` sequence. The current `main` function and the `#if defined(__mips_msa)` conditional are still open at the chunk boundary.

## Instruction Coverage Visible in This Chunk

The chunk contains 5,402 visible test invocations: 168 complete 32-case instruction/lane groups plus the first 26 cases of `mini_s.w`.

The `TEST_3R` matrix covers four-lane-size groups where applicable:

- Absolute/add/saturating add/vector add: `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`.
- Absolute subtract: `asub_s`, `asub_u`.
- Average and rounded average: `ave_s`, `ave_u`, `aver_s`, `aver_u`.
- Division and modulo: `div_s`, `div_u`, `mod_s`, `mod_u`.
- Dot product and dot-product accumulation/subtraction: `dotp_s`, `dotp_u`, `dpadd_s`, `dpadd_u`, `dpsub_s`, `dpsub_u`.
- Horizontal add/subtract: `hadd_s`, `hadd_u`, `hsub_s`, `hsub_u`.
- Multiply/add/subtract vector forms: `maddv`, `msubv`, `mulv`.
- Min/max vector forms: `max_a`, `max_s`, `max_u`, `min_a`, `min_s`, `min_u`.
- Subtract forms: `subs_s`, `subs_u`, `subsus_u`, `subsuu_s`, `subv`.

The `TEST_BIT` matrix covers saturation groups:

- `sat_s.b/h/w/d`
- `sat_u.b/h/w/d`

The `TEST_I5` matrix begins immediate-form coverage:

- Complete groups in this chunk: `addvi.b/h/w/d`, `maxi_s.b/h/w/d`, `maxi_u.b/h/w/d`, `mini_s.b/h`.
- Partial group in this chunk: `mini_s.w`, cases for destination registers `w0` through `w25`.

## State and Data Handling

- All test operands are read from `data` using byte offsets that are multiples of 8. Because `ld.d` loads two doublewords into an MSA register, each source vector uses `data[offset / 8]` and `data[offset / 8 + 1]`.
- Observed results are stored in `out[0]` and `out[1]`, then printed as a 128-bit hex string with the high word first: `out[1]`, then `out[0]`.
- The macros intentionally initialize the destination register before loading sources. This appears to test that the instruction writes the destination even when the architectural destination is independent from both sources. Some invocations intentionally alias destination and source registers, so later source loads can overwrite the pre-inverted sentinel before execution; this is part of the visible test matrix rather than C-level state.
- The `data` table is never mutated in this chunk. `out` is overwritten once per test case.
- Offsets visible in this chunk stay within the declared `data[32]` table. The largest normal offset is 240, which reads `data[30]` and `data[31]`.

## Dependencies

- C library dependency: `<stdio.h>` for `printf`.
- Compiler/assembler dependency: GNU-style inline assembly and MIPS register naming.
- Architecture dependency: MIPS MSA support. The executable test body is compiled only when `__mips_msa` is defined.
- Assembly dependency: the assembler must accept MSA instructions such as `ld.d`, `st.d`, `xori.b`, and all arithmetic mnemonics emitted by the macro arguments.
- ABI/register dependency: the inline assembly uses `$t0` as a temporary GPR and MSA vector registers `$w0` through `$w31`.

## Risks and Edge Cases

- This file is architecture-specific and will not compile the MSA test stream unless the compiler target defines `__mips_msa`.
- The macros use raw instruction strings, so syntax checking is deferred to the target assembler.
- Inline assembly declares `$t0` and `memory` clobbers but does not express clobbers for MSA vector registers. In this generated standalone test style, the vector registers are explicitly named in the assembly templates, but this can be fragile if the compiler tries to allocate or preserve MSA state around the asm blocks.
- The printed format uses `%016llx` with `unsigned long long` values, which matches the declared `data` and `out` element type in this file.
- Test cases include divisions and modulo operations over pattern data that may include zero lanes. Correct behavior depends on MSA instruction semantics for zero divisors and on the Valgrind/MIPS test expectations outside this chunk.
- Register aliasing is common, including destination equal to one or both sources. Any refactor of the harness must preserve the exact assembly load order because aliasing changes which register value reaches the instruction.
- The chunk boundary interrupts an instruction group. A per-file merged report must not treat `mini_s.w` as complete based on this chunk alone.

## Unresolved Cross-Chunk References

- `main` continues beyond line 5495, including the remaining `mini_s.w` cases and later immediate instruction groups.
- The closing `#else`, diagnostic path for non-MSA builds, `#endif`, `return 0`, and final braces are outside this chunk.
- Expected-output files, build-system rules, and Valgrind test harness integration are not visible in this chunk.
- Whether the instruction order is generated from an external script or mirrored in expected output must be resolved from other repository files or later research chunks.
