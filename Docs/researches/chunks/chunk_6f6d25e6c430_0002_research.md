# Chunk Research: chunk_6f6d25e6c430_0002

Source path: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 2803-5342

## Scope

This chunk is a middle slice of the large AArch64 integer-instruction regression test function `test_arith()`. It is entirely inside the `#if TEST_BFM` region that emits the huge bitfield-move test matrix. The range starts mid-way through the 64-bit `ubfm`/`sbfm`/`bfm` sweep at `mov x3, x5 ; ubfm x3, x4, #42, #3` and ends mid-way through the 32-bit sweep at `mov x3, x5 ; ubfm w3, w4, #1, #10`.

The chunk contains generated-style `TESTINST3(...)` invocations only. It has no function declarations, local variable declarations outside macro expansion, loops, branches, preprocessor directives, or closing braces. The visible lines are test data plus inline-assembly instruction strings consumed by the macro definitions near the top of the file.

## APIs And Test Surface

- The only invoked API is the file-local `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` macro.
- There are 2,533 visible `TESTINST3` invocations in this requested line range. The source range contains 2,540 physical lines, with the difference coming from blank or non-matching lines in the exact extraction/counting method.
- Every invocation passes `RD=x3`, `RM=x4`, `RN=x5`, and `carryin=0`.
- Every instruction string has the shape `mov x3, x5 ; <bfm-op> <dest>, <src>, #immr, #imms`. The leading `mov x3, x5` seeds the destination register before running the bitfield instruction, which matters for `bfm` because it merges into the original destination value.
- The operation coverage in this chunk is balanced across the three bitfield families: 845 `ubfm` cases, 844 `sbfm` cases, and 844 `bfm` cases.
- The first part tests 64-bit destinations and sources: `ubfm x3, x4`, `sbfm x3, x4`, and `bfm x3, x4`.
- The final part tests 32-bit destinations and sources: `ubfm w3, w4`, `sbfm w3, w4`, and `bfm w3, w4`.
- For each visible immediate pair, the generator usually emits 30 lines: 10 input pairs multiplied by the three instruction variants. Two boundary pairs are partial because this chunk starts and ends in the middle of larger generated groups: `#42, #3` has 24 visible lines and `#1, #10` has 19 visible lines.

Visible immediate-pair coverage:

- 64-bit `x3, x4`: starts with the tail of `#42, #3`, then covers `#42` with `#16`, `#29`, `#42`, `#55`, `#60`, `#61`, `#62`, `#63`; covers `#55`, `#60`, `#61`, `#62`, and `#63` against the visible second-immediate set `#0`, `#1`, `#2`, `#3`, `#16`, `#29`, `#42`, `#55`, `#60`, `#61`, `#62`, `#63`.
- 32-bit `w3, w4`: covers `#0` with `#0`, `#1`, `#2`, `#3`, `#10`, `#17`, `#24`, `#28`, `#29`, `#30`, `#31`; then covers `#1` with `#0`, `#1`, `#2`, `#3`, and the visible beginning of `#10`.

## Control Flow

There is no explicit C control flow in this chunk. Runtime control is linear through macro-expanded statements when `test_arith()` executes and `TEST_BFM` is nonzero.

For each `TESTINST3` expansion, the generated runtime sequence is:

1. Build `nzcv_in` from `carryin`, which is always zero in this chunk.
2. Use inline assembly to write NZCV with `msr nzcv,%4`.
3. Move `RMval` into the named `RM` register, here `x4`.
4. Move `RNval` into the named `RN` register, here `x5`.
5. Execute the instruction string, which first copies `x5` into `x3` and then performs the selected `ubfm`, `sbfm`, or `bfm` operation using `x4`/`w4`.
6. Copy destination register `x3` back to the C output variable.
7. Read NZCV back with `mrs`.
8. Print a formatted one-line result containing the instruction text, output register value, input operands, carry-in, and NZCV flags.

Because the chunk is in the `#if TEST_BFM` block, compiling with `-DTEST_BFM=0` removes all of these tests.

## State And Data Effects

- The visible C text itself declares no persistent state. All state effects come from the `TESTINST3` macro's local variables and inline assembly.
- Each test mutates architectural registers `x3`, `x4`, and `x5` in the inline assembly block and declares those clobbers to the compiler through macro arguments.
- Each test writes and reads NZCV. The bitfield instructions under test are expected not to alter condition flags, so the printed NZCV value helps catch translator/emulator flag side effects.
- Each test writes to stdout via `printf` in the macro expansion.
- The input values are hard-coded 64-bit constants. For the 32-bit `w3`/`w4` instructions, the architecture-level operation observes the low 32 bits of `x4` and writes a zero-extended result into `x3`.
- `bfm` behavior depends on the preloaded destination value from `x5`; `ubfm` and `sbfm` do not use the old destination value in the same way, but they still share the same macro input/print format.

## Dependencies

- Depends on the macro definitions near the top of `integer.c`, especially `TESTINST3`, the `ULong` typedef, and the `printf` formatting used by all instruction tests.
- Depends on `test_arith()` surrounding this range. This chunk is not syntactically standalone; the enclosing function starts at line 151, the `#if TEST_BFM` block starts at line 541, and the closing `#endif` appears later at line 8505.
- Depends on an AArch64 compiler/assembler accepting the embedded instruction strings and system-register operations `msr nzcv` and `mrs nzcv`.
- Depends on Valgrind or native AArch64 execution semantics for `ubfm`, `sbfm`, and `bfm`, including wraparound immediate behavior, signed-vs-unsigned extension, destination merging, 32-bit zero-extension, and NZCV preservation.
- Depends on stdout comparison infrastructure outside this chunk: these calls print observed behavior; expected output and test harness interpretation are not in this range.
- Compile-time dependency on `TEST_BFM`; the file comments note that this block is very large and can be disabled because it takes substantial compile/run time.

## Risks And Invariants

- The range starts and ends mid-generated group. A chunk-local reader must not infer that the first and last immediate pairs are complete.
- The instruction strings include leading spaces before `bfm` in `" ;  bfm ..."` for alignment with the other mnemonics. This is harmless for assembly, but expected-output matching includes the instruction string printed by `printf`, so whitespace changes can affect test baselines.
- The macro uses fixed register names passed as macro tokens and also lists them as clobbers. Changing register choices or using registers that conflict with compiler allocation constraints could make the inline assembly invalid or miscompile.
- The `mov x3, x5` prefix is part of the semantics under test for `bfm`; removing it would change destination-merge coverage.
- All visible carry inputs are zero. Any claim about carry-in variation for these bitfield tests must be validated against other chunks, not this one.
- The chunk stresses edge immediate values near the 64-bit boundary (`#60` through `#63`) and the 32-bit boundary (`#28` through `#31`). These are high-risk cases for decoder/IR lowering off-by-one errors, wraparound extraction, sign extension, and zero extension.
- Because this is generated data, individual hex constants are not self-documenting. Manual edits to one operand can silently alter expected coverage without changing compile-time structure.
- `TEST_BFM=1` greatly increases compile and runtime size. Tooling that parses or transforms this file must tolerate thousands of repeated macro calls without assuming handwritten structure.

## Unresolved Cross-Chunk References

- Lines before 2803 contain the start of `test_arith()`, the macro definitions, and the beginning of the `TEST_BFM` matrix, including earlier 64-bit immediate pairs such as the head of `#42, #3`.
- Lines after 5342 contain the remainder of the 32-bit BFM matrix, including the rest of `#1, #10`, later `immr`/`imms` combinations through `#31`, the `#endif /* if TEST_BFM */`, and subsequent non-BFM integer tests.
- Expected-output files or harness definitions that consume the printed lines are outside this chunk.
- The generator or script that produced this exhaustive-looking table is not visible here, so the rationale for exactly 10 operand pairs per immediate combination must be inferred from pattern rather than proven from this chunk alone.
