# Chunk Research: chunk_5ba1384086d0_0002

Source path: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 4758-9014

## Scope

This chunk is a large middle slice of `main()` in the MIPS MSA/FPU test program. It contains generated-style test invocations only; it does not define new C functions, types, macros, or data arrays. The visible calls exercise MIPS MSA floating-point vector instructions through the file-level test macros defined earlier.

The slice starts at the final visible `fsueq.d` invocation from a preceding comparison group and then covers complete groups for `fsule`, `fsult`, `fsun`, `fsune`, `fclass`, `fadd`, `fmul`, `fdiv`, `fsub`, `fexp2`, and `fmadd`. It ends in the middle of the `fmsub.w` group.

## APIs Exercised

The chunk uses three local macro APIs:

- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` for three-register MSA operations. It loads two 128-bit vector operands from `data`, executes the named MSA instruction, stores the destination vector in global `out`, reads `msacsr`, and prints operands, result, and status.
- `TEST_2RF(instruction, data, offset, WD, WS)` for two-register MSA operations. In this chunk it is used only for `fclass.w` and `fclass.d`.
- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` for fused three-register tests where the destination register is also initialized from a third data offset before the instruction runs. It prints the initial destination operand as well as source operands, result, and `msacsr`.

The instruction coverage visible in this line range is:

- One trailing `TEST_3RF("fsueq.d", ...)` at line 4758.
- 100 calls each for `fsule.w`, `fsule.d`, `fsult.w`, `fsult.d`, `fsun.w`, `fsun.d`, `fsune.w`, and `fsune.d`.
- 32 calls each for `fclass.w` and `fclass.d`.
- Inside the rounding-mode loop, 100 calls each for `fadd.w`, `fadd.d`, `fmul.w`, `fmul.d`, `fdiv.w`, `fdiv.d`, `fsub.w`, `fsub.d`, `fexp2.w`, and `fexp2.d`.
- Inside the same loop, 1000 calls each for `fmadd.w` and `fmadd.d`.
- The first 388 visible calls for `fmsub.w`; that group continues after this chunk.

All instruction names are passed as string literals to inline assembly through the macros. The operand data sources are the global `dataf` array for `.w` single-precision lanes and the global `datad` array for `.d` double-precision lanes.

## Control Flow

The chunk is straight-line macro expansion inside `main()` except for the inherited rounding-mode loop that begins just before the arithmetic groups. The comparison and classification tests at the beginning of this slice run with the current `msacsr` value set earlier in `main()`, which is initialized to zero before the non-rounding-sensitive instruction batches.

After the `fclass.d` group, the surrounding function enters `for (i = 0; i < 4; i++)`. At each iteration it assigns `msacsr = i`, then runs the floating arithmetic and fused arithmetic test matrices. Therefore every `fadd`, `fmul`, `fdiv`, `fsub`, `fexp2`, `fmadd`, and visible `fmsub.w` invocation in this chunk is executed once per rounding-mode value 0 through 3 at runtime.

Each macro invocation expands to inline MSA assembly with no C-level branching. The effective per-test flow is: set MSA control/status from `msacsr`, load vector registers from `dataf` or `datad`, optionally initialize/clobber the destination register, execute the target instruction, store the result to `out`, read back `msacsr`, and print one formatted line.

## State And Data Effects

The main mutable state touched by this chunk is:

- `msacsr`: used as both input and output to the inline assembly. Comparison/classification tests inherit the prior zero value; arithmetic/fused tests are run under all four low rounding-mode values via the loop.
- `out[2]`: overwritten by every `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` invocation with the destination MSA vector result.
- MSA vector registers `w0` through `w31`: individual invocations use many different destination and source register combinations. Some calls intentionally alias destination and source registers, such as `w14, w14, w14`, to test read/write hazards and in-place behavior.
- Standard output: each macro emits a deterministic textual trace containing instruction name, register operands, source data words, result words, and `msacsr`.

The data arrays are read-only in this chunk. Offsets for `.w` tests range over byte offsets such as 0 through 72 in `dataf`, giving 128-bit windows over packed single-precision values that include infinities, signed zeros, subnormals, normal finite values, quiet NaNs, and signaling-NaN encodings. Offsets for `.d` tests range over 0 through 144 in `datad`, giving 128-bit windows over double-precision pairs with analogous edge cases.

## Dependencies

This chunk depends on earlier file content for all executable meaning:

- Global arrays `dataf` and `datad` provide packed input bit patterns.
- Global `out` and `msacsr` are the shared result/status state used by the macros.
- Macro definitions for `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` supply the inline assembly, MSA control/status access, register loads/stores, and printf formatting.
- The enclosing `#if defined(__mips_msa)` in `main()` means this code only compiles on toolchains that expose MIPS MSA assembler support.
- The inline assembly depends on MIPS register names, MSA vector register syntax, `ctcmsa`, `cfcmsa`, `ld.d`, `st.d`, and the tested MSA FPU instructions.
- Runtime output depends on `printf` from `<stdio.h>`.

No external Valgrind helper API is called directly in this chunk; this is a standalone instruction-output test source that Valgrind's test harness can compile and compare.

## Risks And Invariants

- The chunk is highly repetitive and generated-looking. A single wrong instruction literal, offset, or register operand would still compile but could silently reduce coverage or change expected output.
- The line range crosses logical group boundaries. It starts with only the final `fsueq.d` test and ends before the rest of `fmsub.w`; chunk-local counts are not full-file totals.
- Register alias cases are intentional. Simplifying repeated calls or normalizing operands could remove coverage for destination/source overlap behavior.
- Offset choices are part of the test matrix. `.w` offsets are 8-byte stepped over `dataf`, while `.d` offsets are 16-byte stepped over `datad`; changing this relationship would alter lane alignment and input pairing.
- The arithmetic groups rely on the active `msacsr` loop. Moving calls outside the loop or changing `msacsr` handling would lose rounding-mode coverage.
- Many inputs include NaN, infinity, signed zero, and subnormal encodings. These are important for exception/status behavior, unordered comparisons, classification results, and Valgrind MSA emulation fidelity.
- The inline assembly clobber lists are inside the macros rather than visible in this chunk. Any compiler or assembler portability issue must be resolved at the macro-definition level, not in these call sites.

## Unresolved Cross-Chunk References

- Lines before 4758 contain the beginning of `main()`, the initial `msacsr = 0`, earlier non-rounding-sensitive groups such as `fmax`, `fmin`, comparison groups before `fsueq.d`, and nearly all of the `fsueq.d` group.
- The `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` macro definitions are above this chunk. Their inline assembly bodies determine the exact side effects and output format.
- The `for (i = 0; i < 4; i++)` statement and `msacsr = i` assignment are visible near the start of this chunk's arithmetic section but conceptually belong to the larger rounding-sensitive region that continues beyond line 9014.
- Lines after 9014 continue the `fmsub.w` matrix, likely proceed into additional fused or conversion instruction groups, close the rounding-mode loop, and eventually close `main()` and the `__mips_msa` conditional.
- The full expected-output contract is not visible in this source chunk. It depends on the surrounding Valgrind test metadata and any checked-in expected stdout/stderr files for this MIPS32 MSA test.
