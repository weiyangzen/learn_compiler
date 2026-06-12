# Chunk Research: chunk_d62daa621d36_0002

Source: `sources/valgrind/none/tests/mips64/msa_arithmetic.c`
Line range: 5496-5794

## Scope

This chunk is the tail of `main` in the MIPS MSA arithmetic test. It starts in the final six `mini_s.w` immediate-minimum test cases, covers complete `mini_s.d`, `mini_u.{b,h,w,d}`, and `subvi.{b,h,w,d}` test groups, then closes the `#if defined(__mips_msa)` conditional and returns from `main`.

The chunk consists entirely of `TEST_I5(...)` invocations plus the non-MSA fallback `printf`, preprocessor close, and function return/brace. There are no local helper definitions in this range.

## APIs and Macro Surface

- `TEST_I5(instruction, offset, WD, WS, imm)` is the only test macro used in lines 5496-5789. It is defined earlier in the file and expands to one inline assembly block followed by one formatted `printf`.
- The macro API takes:
  - an instruction string such as `"mini_s.d"` or `"subvi.w"`;
  - a byte offset into the global `data` array;
  - MSA destination and source registers `WD` and `WS`;
  - a literal immediate operand.
- For each invocation, the macro loads a 128-bit vector from `data + offset` into `WD`, inverts `WD` with `xori.b`, reloads `WS` from the same offset, executes the requested MSA immediate instruction as `instruction $WD, $WS, imm`, stores `WD` into global `out`, and prints the resulting destination vector plus the source vector.
- The non-MSA path at lines 5790-5792 calls `printf("This test requires MSA extension.\n")`.
- `main` returns `0` at line 5793.

## Instruction Coverage in This Chunk

The visible `TEST_I5` groups are:

- `mini_s.w`: 6 trailing word-lane signed immediate minimum tests, completing the group that began before this chunk.
- `mini_s.d`: 32 doubleword-lane signed immediate minimum tests.
- `mini_u.b`: 32 byte-lane unsigned immediate minimum tests.
- `mini_u.h`: 32 halfword-lane unsigned immediate minimum tests.
- `mini_u.w`: 32 word-lane unsigned immediate minimum tests.
- `mini_u.d`: 32 doubleword-lane unsigned immediate minimum tests.
- `subvi.b`: 32 byte-lane immediate subtract tests.
- `subvi.h`: 32 halfword-lane immediate subtract tests.
- `subvi.w`: 32 word-lane immediate subtract tests.
- `subvi.d`: 32 doubleword-lane immediate subtract tests.

The test pattern is one generated case per destination register `w0` through `w31` for each complete instruction variant. Most groups use offsets `0, 8, 16, ..., 240` for `w0` through `w30`, then a non-sequential offset for `w31`. The offset is still 8-byte aligned and indexes a 128-bit vector pair through `data[offset / 8]` and `data[offset / 8 + 1]`.

## Control Flow

Control flow is linear. When compiled with `__mips_msa` defined, execution enters this chunk from earlier test groups, runs each `TEST_I5` case in source order, reaches `#endif`, and returns `0`.

Each macro invocation is an isolated inline assembly sequence:

1. Move the address of global `data` into `$t0`.
2. Load `WD` from the selected 128-bit vector.
3. Invert `WD` bytewise as a destination prefill.
4. Load `WS` from the same selected vector.
5. Execute the named MSA immediate arithmetic instruction.
6. Move the address of global `out` into `$t0`.
7. Store the destination vector to `out`.
8. Print the observed result and source data.

If `__mips_msa` is not defined, none of the MSA tests are compiled; this chunk only prints the skip message and returns success.

## State and Data Dependencies

- Reads global `data[32]`, declared earlier as 32 `unsigned long long` values. The largest offset in this chunk is `240`, so the macro reads `data[30]` and `data[31]`, staying within the 256-byte backing array.
- Writes global `out[2]` after every test invocation. `out` is overwritten each time and is used immediately for printing.
- Uses MSA vector registers `w0` through `w31` directly in inline assembly. These are architectural vector registers, not C variables.
- Uses MIPS GPR `$t0` as a temporary address register and declares `"t0"` plus `"memory"` as clobbers through the macro.
- `WD == WS` appears in some cases, for example `w30, w30` and lanes where the destination/source are intentionally the same. Those cases test in-place instruction behavior. The macro reloads `WS` after the destination prefill, so when `WD` and `WS` alias, the source load overwrites the prefill before executing the instruction.
- `w0` is used as a normal MSA vector register. It should not be confused with MIPS GPR `$zero`.

## Immediate Semantics Visible Here

- `mini_s.*` uses signed 5-bit immediates. This chunk includes boundary-relevant values such as `-16`, `-15`, `15`, and mixed negative/positive immediates.
- `mini_u.*` uses unsigned 5-bit immediates in the visible range `0..31`, including boundary values `0` and `31`.
- `subvi.*` also uses immediates in the visible range `0..31`, including `0`, which is useful for confirming the subtract-immediate identity case for affected lanes.

## External Dependencies

- Requires a compiler/assembler that accepts MIPS MSA inline assembly and register names `$w0` through `$w31`.
- Requires the `__mips_msa` feature macro for the test body to compile. Without it, the file intentionally compiles only the fallback message.
- Depends on the earlier `TEST_I5` macro definition and the global `data`/`out` declarations.
- Depends on `stdio.h` for `printf`.
- Runtime behavior is architecture-specific and intended for Valgrind's MIPS64 MSA test coverage.

## Risks and Edge Cases

- The chunk begins mid-group at line 5496. A per-file interpretation of `mini_s.w` coverage must merge with the preceding lines 5470-5495 to see the full 32-case group.
- The macro emits instruction names from string literals into inline assembly. Typos in an instruction literal would become assembler failures, not C type errors.
- Output correctness is validated externally by expected stdout or harness comparison; this file itself only prints results and does not assert.
- The destination prefill with `xori.b` helps expose missing writes for non-aliasing cases, but aliasing `WD == WS` cases necessarily reload the same register as the source before the instruction. Those cases still cover legal in-place semantics but do not preserve the prefill sentinel.
- The inline assembly uses `.set noreorder`; assembler or ABI differences around MSA support could affect build portability.
- The test assumes all selected offsets identify full 128-bit vectors in `data`. This is true for the visible offsets because they are 8-byte aligned and no greater than `240`.

## Unresolved Cross-Chunk References

- `TEST_I5` is defined before this chunk; its full behavior is required to understand the generated assembly and print format.
- The global `data` and `out` declarations are before this chunk and provide the backing vectors and result buffer.
- The `main` function and the surrounding `#if defined(__mips_msa)` begin before this chunk.
- `mini_s.w` coverage begins before this range; only its last six invocations are visible here.
- Any expected-output files, build-system rules, or Valgrind harness logic that consume the printed output are outside this chunk.
