# Chunk Research: chunk_e8411fd6e186_0001

Source path: `sources/valgrind/none/tests/mips32/fp_r6.c`
Line range: 1-4851

## Scope

This chunk is the opening portion of the Valgrind `none/tests/mips32/fp_r6.c` test program. It defines the input fixtures, inline-assembly test macros, and the first large portion of `main()` for MIPS32 Release 6 floating-point instruction coverage.

The visible runtime body is guarded by `#if (__mips_isa_rev >= 6)`, so the test vectors in this range are compiled only for MIPS ISA revision 6 or later. Within that guard, the chunk covers complete test blocks for `max`, `maxa`, `min`, `mina`, `maddf`, `msubf`, `rint`, `sel`, `seleqz`, `selnez`, `class`, many quiet comparison opcodes, and the start of signaling single-precision comparisons. The requested range ends in the middle of the `cmp.sult.s` matrix.

## APIs And Data Defined

- Includes `<stdio.h>` for `printf`.
- Defines two unions, `u_double` and `u_float`, with floating members and oversized raw-bit arrays. They are visible in this chunk but are not referenced by the visible test code.
- Defines numeric input arrays:
  - `mem[]`: 31 `double` test values including positives, negatives, zero, small fractions, and large magnitudes.
  - `mem1[]`: 31 `float` test values with a similar distribution.
  - `mem2[]`: 12 `unsigned int` values; visible but unused in this chunk.
  - `condition[]` and `condition1[]`: 64-bit and 32-bit raw condition patterns used by selection tests.
  - `flt[]` and `dbl[]`: raw IEEE-754-like bit patterns for negative infinity, finite negatives, negative zero-like/subnormal patterns, positive zero, positive finite values, positive infinity, quiet NaN-ish values, and signed paired magnitudes.
- Defines macro APIs that generate inline MIPS FPU assembly:
  - `TEST1_S` and `TEST1_D`: load two operands, seed FCSR with `0xC0000`, execute a binary `.s` or `.d` instruction, read FCSR, store the result, and print operands/result/FCSR.
  - `TEST2_S` and `TEST2_D`: load `fs`, `ft`, and initial `fd`, seed FCSR with `0xC0000 | rm`, execute ternary fused operations such as `maddf`/`msubf`, read FCSR, store result, and print.
  - `TEST3_S` and `TEST3_D`: load `fs`, `ft`, and raw/initial `fd`, execute selection-style operations, store result, and print raw selector state plus result.
  - `TEST3_Sv2` and `TEST3_Dv2`: variant selection harness for `seleqz`/`selnez` where the condition is passed in the `ft` slot and printed as raw bits.
  - `TEST4_S` and `TEST4_D`: load one operand, seed FCSR with `0xC0000 | rm`, execute unary rounding-like operations, read FCSR, store result, and print.
  - `TEST5_S` and `TEST5_D`: load one raw floating-point pattern, execute `class.s`/`class.d`, store the resulting FP register bits into an unsigned output, and print raw input/output.
  - `TEST_CMP_S` and `TEST_CMP_D`: load raw single/double operands, seed FCSR with `0xC0000`, execute an R6 compare instruction, read FCSR, store the raw compare result, and print operands/result/FCSR.

## Control Flow

- `main()` begins at line 318 and declares `rm` inside the MIPS R6 guard.
- The first straight-line section runs 30-register sweep tests for `max.s`, `maxa.s`, `min.s`, `mina.s`, `max.d`, `maxa.d`, `min.d`, and `mina.d`.
- A `for (rm = 0; rm < 4; rm++)` loop runs the rounding-mode-sensitive blocks for `maddf.s`, `msubf.s`, `maddf.d`, `msubf.d`, `rint.s`, and `rint.d`. Each iteration changes the low FCSR rounding-mode bits through `0xC0000 | rm`.
- After the loop, straight-line selection and classification blocks test `sel.s/.d`, `seleqz.s/.d`, `selnez.s/.d`, and `class.s/.d`.
- The remainder of the visible chunk is generated-style comparison coverage. Each comparison opcode has a 12-by-12 operand matrix over `flt[]` or `dbl[]`, with destination/source registers sliding through the FPU register file.
- Complete comparison blocks visible in this chunk include single-precision `cmp.af`, `cmp.un`, `cmp.eq`, `cmp.ueq`, `cmp.lt`, `cmp.ult`, `cmp.le`, `cmp.ule`, `cmp.or`, `cmp.une`, `cmp.ne`; double-precision versions of the same predicates; and signaling single-precision `cmp.saf`, `cmp.sun`, `cmp.seq`, `cmp.sueq`, and `cmp.slt`.
- The chunk ends after line 4851 during `cmp.sult.s`, after the row for `flt[2]` against `flt[11]`. The rest of `cmp.sult.s` starts at line 4852 and is outside this report's range.

## State And Data Effects

- Runtime side effects are deliberate writes to the FPU register file, FCSR register `$31`, temporary stack/local outputs, and stdout.
- `ctc1` writes FCSR before most arithmetic and comparison tests. `cfc1` reads the resulting FCSR back into the local `fpcsr` variable so exception/condition/status behavior appears in expected output.
- `l.s`/`l.d` load operands from the fixture arrays into named FPU registers, and `s.s`/`s.d` store raw result bits or numeric results into local C variables.
- `rm` is the only visible mutable C state affecting behavior. It cycles through four rounding modes for `TEST2_*` and `TEST4_*`.
- The fixture arrays are global read-only-in-practice data, though not declared `const`.
- The output stream is part of the test contract: every macro emits a deterministic text line consumed by `fp_r6.stdout.exp`.

## Dependencies

- Build/test integration is visible in `sources/valgrind/none/tests/mips32/Makefile.am`, which lists `fp_r6` in `check_PROGRAMS` and distributes `fp_r6.stdout.exp` plus `fp_r6.vgtest`.
- `sources/valgrind/none/tests/mips32/fp_r6.vgtest` requires `../../../tests/mips_features fpu` and `../../../tests/mips_features mipsr6`, then runs `prog: fp_r6` with `vgopts: -q`.
- The source depends on a MIPS toolchain accepting GCC-style `__asm__ volatile`, MIPS FPU register names like `f0` through `f31`, and MIPS32r6 floating-point mnemonics such as `max.s`, `maddf.d`, `class.s`, and `cmp.sult.s`.
- Expected behavior depends on target FPU/FCSR semantics, floating-point exception flag behavior, NaN/infinity classification, and endianness-stable formatting of raw integer outputs.
- The C preprocessor symbol `__mips_isa_rev` controls whether the main body is compiled; non-R6 builds do not execute these visible tests.

## Risks And Invariants

- The inline assembly constraints are tightly coupled to GCC/Clang MIPS syntax. Register clobbers are emitted from macro parameters via `#FD`, `#FS`, and `#FT`; changing register spelling or macro call shape can break compilation or let the compiler mis-handle FPU state.
- Many macro invocations intentionally omit a trailing semicolon because the macro expands to a complete block. Adding or removing semicolons inconsistently can alter formatting only in some call sites, but malformed edits can still break the generated test body.
- `TEST_CMP_*` matrices are repetitive and easy to corrupt by copy/paste. Each predicate expects a complete 12-by-12 coverage grid, so missing one line changes stdout and reduces operand coverage.
- The chunk boundary cuts through a comparison matrix. Local validation of this chunk alone will see an incomplete `cmp.sult.s` block even though the full source continues it.
- `ctc1`/`cfc1` FCSR manipulation is part of the observable test result. Any change to initial `0xC0000`, `rm` handling, or instruction ordering will alter expected stdout and may mask Valgrind FPU emulation bugs.
- Raw bit arrays such as `flt[]` and `dbl[]` are intentionally not typed as `float`/`double`; they are fed through memory operands and loaded with floating loads. Converting them to floating literals would change NaN/sign/subnormal payload coverage.
- The `u_double`, `u_float`, and `mem2` definitions appear unused here. Removing them without checking later chunks or historical test generation could break external assumptions or indicate that other chunks once referenced them.

## Unresolved Cross-Chunk References

- Lines after 4851 contain the remainder of `cmp.sult.s`, additional signaling single-precision comparison blocks, signaling double-precision comparison blocks, the closing `#endif`, and `main()` return/closure.
- The full expected-output contract is in `fp_r6.stdout.exp`; this chunk alone cannot prove the visible output order is complete.
- The behavior of `__mips_isa_rev < 6` builds is determined by the rest of `main()` and surrounding build configuration outside the requested slice.
- Any final judgment on whether `u_double`, `u_float`, and `mem2` are dead data needs a full-file check or historical context beyond this chunk.
