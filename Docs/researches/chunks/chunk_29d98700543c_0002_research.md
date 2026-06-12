# Chunk Research: chunk_29d98700543c_0002

Source path: `sources/valgrind/none/tests/mips32/msa_arithmetic.c`
Line range: 5496-5794

## Scope

This chunk is the closing part of the `main()` test body for the MIPS MSA arithmetic test. It continues a generated-looking sequence of `TEST_I5` macro invocations, starting near the end of the `mini_s.w` coverage, then covers full `.d` signed-min-immediate coverage, unsigned-min-immediate coverage across byte/halfword/word/doubleword lanes, subtract-immediate-vector coverage across the same lane widths, and finally closes the `#if defined(__mips_msa)` branch.

The visible code is not algorithmic C logic. It is a table of test cases that expands into inline assembly and `printf()` output through `TEST_I5`, followed by the non-MSA fallback message and `return 0`.

## APIs And Test Surface

- The only local API used in this range is `TEST_I5(instruction, offset, WD, WS, imm)`, defined earlier in the file.
- Each call supplies an MSA instruction mnemonic string, an offset into the global `data` array, a destination MSA vector register, a source MSA vector register, and a 5-bit immediate value.
- Instruction families visible in this chunk:
  - `mini_s.w`: final six signed minimum immediate word-lane cases.
  - `mini_s.d`: 32 signed minimum immediate doubleword-lane cases.
  - `mini_u.b`, `mini_u.h`, `mini_u.w`, `mini_u.d`: 32 cases each for unsigned minimum immediate over byte, halfword, word, and doubleword lanes.
  - `subvi.b`, `subvi.h`, `subvi.w`, `subvi.d`: 32 cases each for subtract-vector-immediate over byte, halfword, word, and doubleword lanes.
- The immediate ranges differ by instruction family: `mini_s.*` uses signed-looking literals, including negative values such as `-16`, while `mini_u.*` and `subvi.*` use nonnegative immediates in the `0..31` range.
- The destination registers cover `w0` through `w31` for each complete instruction/lane group. Several cases intentionally use the same source and destination register, for example `w30, w30`, to exercise in-place behavior.

## Control Flow

At runtime, control reaches this chunk only inside `main()` and only when `__mips_msa` is defined at compile time.

For each `TEST_I5` expansion:

1. Inline assembly moves the address of global `data` into `$t0`.
2. It loads 128 bits from `data + offset` into the destination MSA register using `ld.d`.
3. It applies `xori.b` with `0xff` to the destination register before loading the true source register. This poisons the destination with a non-source value before the tested instruction runs.
4. It loads the source MSA register from the same `data + offset`.
5. It emits the requested immediate-form MSA instruction, such as `mini_u.w $w28, $w30, 10`.
6. It stores the destination register to global `out` with `st.d`.
7. It prints the instruction, destination register value from `out`, and the source vector value from `data`.

After the final MSA test, the chunk closes the MSA-only branch. If the file is built without `__mips_msa`, the alternative branch prints `This test requires MSA extension.` and performs no vector tests. Both branches return `0`.

## State And Data Effects

- The chunk reads from the global `data[32]` vector corpus through offsets from `0` to `240`, plus selected repeated offsets for `w31` cases.
- Each test writes two 64-bit words to global `out[2]`; the previous result is overwritten on every `TEST_I5` call.
- Each test writes one line to standard output through `printf()`. The output is the observable oracle for Valgrind's MSA instruction behavior.
- Inline assembly mutates MSA vector registers named by the macro arguments and clobbers `$t0` and `memory`.
- The C variables `argc` and `argv` are not used in this chunk or in the visible `main()` body.

## Dependencies

- The `TEST_I5` macro is defined earlier in the same file and supplies the inline assembly template plus the print format.
- Global `data` and `out` are defined earlier in the same file and are shared by all test macros.
- The code depends on a MIPS toolchain that accepts MSA register names, MSA instructions, `.set push`, `.set noreorder`, `ld.d`, `st.d`, and the immediate syntax emitted by macro stringification.
- The `__mips_msa` preprocessor symbol controls whether the test cases compile or the fallback message is used.
- `stdio.h` is required for `printf()`.
- Runtime validation depends on Valgrind's MIPS/MSA instruction implementation and on the surrounding test harness comparing stdout against expected output.

## Risks And Invariants

- The chunk starts mid-family at `mini_s.w`, so interpreting the complete word-lane signed-min coverage requires the preceding chunk.
- `TEST_I5` stringifies the immediate directly into assembly. Negative immediates for `mini_s.*` must stay within the instruction's signed immediate encoding accepted by the assembler.
- Offsets are byte offsets into an `unsigned long long data[32]` array and are divided by 8 in the print path. They must remain 8-byte aligned and within the 256-byte `data` object.
- The repeated `w31` cases use non-sequential offsets rather than the regular `0..240` stride. This appears deliberate to vary input vectors for the final register case and should not be normalized mechanically.
- Some source/destination pairs alias, especially `w30, w30` and same-register cases such as `w18, w18`; this is important for testing destructive destination semantics.
- The non-MSA fallback is the only behavior on non-MSA builds. Accidentally moving `#else` or `#endif` would either expose MSA assembly to unsupported builds or skip tests on supported builds.
- The printed order is part of the test contract. Reordering calls changes stdout even if individual instruction behavior is unchanged.

## Unresolved Cross-Chunk References

- The beginning of `main()` and the earlier MSA arithmetic families are outside this chunk.
- The first `mini_s.w` cases are before line 5496; this range only includes its final six calls.
- `TEST_I5`, `TEST_3R`, `TEST_BIT`, `data`, and `out` are defined before the requested range.
- Expected-output files or harness rules that consume this stdout are outside this source chunk.
- The precise ISA semantics of `mini_s`, `mini_u`, and `subvi` are external to the C file and live in the MIPS MSA specification and Valgrind's decoder/execution implementation.
