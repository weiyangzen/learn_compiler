# Chunk Research: chunk_f77d45bfed94_0002

Source path: `sources/valgrind/none/tests/mips32/mips32_dspr2.c`

Line range: 4122-4683

## Scope

This chunk is the final portion of `main()` in the MIPS32 DSP ASE revision 2 standalone test program. It begins inside the already-open `SHRLV.PH` test group, then covers the complete groups for:

- `SUBQH.PH`
- `SUBQH_R.PH`
- `SUBQH.W`
- `SUBQH_R.W`
- `SUBU.PH`
- `SUBU_S.PH`
- `SUBUH.QB`
- `SUBUH_R.QB`

The chunk ends the compile-time MIPS feature guard with `#endif`, then returns `0` from `main()`.

## APIs And Harness Macros

The visible code does not define new C APIs. It is a sequence of calls to previously defined test macros that expand into inline MIPS assembly and diagnostic `printf()` output.

Primary macro dependencies visible in this chunk:

- `TESTDSPINST_RD_RS_RT_NODSPC(instruction, RSval, RTval, RD, RS, RT)` is used for `shrlv.ph`, all `subqh*` variants, and all `subuh*` variants. It initializes destination register `RD` to zero, moves the two input values into the named source registers, emits `.set dspr2`, executes the literal instruction string, moves the destination register into a C `out` variable, and prints `instruction`, `RSval`, `RTval`, and `out`.
- `TESTDSPINST_RD_RS_RT_DSPC(instruction, RSval, RTval, RD, RS, RT)` is used for `subu.ph` and `subu_s.ph`. It additionally clears DSPControl via `wrdsp $zero, 0x3f` before the instruction and reads DSPControl via `rddsp %1, 0x3f` after execution, then prints the result and DSP control word.
- All instruction strings include explicit architectural registers such as `$t0`, `$t1`, `$t2`, `$t3`, `$t4`, `$t5`, `$t6`, `$t7`, and `$t8`; the macro parameters repeat these register names as tokens so GCC knows which registers are clobbered.

The macro-expanded assembly relies on the assembler accepting `.set dspr2` and the target compiler exposing MIPS register names in inline assembly. This file is therefore not portable C; it is a target-specific instruction validation program.

## Control Flow

Control flow in this chunk is linear and deterministic:

1. Continue the `SHRLV.PH` group that started before line 4122, executing the remaining variable logical right shift tests for packed halfwords.
2. Print a section banner for each later instruction family using `printf("-------- ... --------\n")`.
3. For each banner, run a fixed table of inline-assembly test cases over repeated operand patterns.
4. For most groups, record only the resulting destination register value.
5. For `SUBU.PH` and `SUBU_S.PH`, record both the destination register and DSPControl state, because unsigned subtract and saturating unsigned subtract can affect DSP condition/overflow bits.
6. Close the `#if (__mips==32) && (__mips_isa_rev>=2)` block opened near the start of `main()`.
7. Return `0`.

There are no loops or branches in this chunk. The high volume of tests is produced by manual macro invocation rather than data-driven iteration.

## State And Data Flow

The only persistent C-level state touched by the visible code is temporary state inside macro expansions:

- `out` holds the destination register value copied back from the inline assembly.
- `dspCtrl` is created only by the DSPControl-aware macro used for `subu.ph` and `subu_s.ph`.
- `RSval` and `RTval` are immediate constants passed through C input operands into the chosen MIPS registers.

Architectural state affected inside each macro expansion:

- General-purpose MIPS temporary registers named in each test are loaded with inputs and clobbered.
- Destination registers are initialized to zero before each instruction so stale register contents do not influence results.
- For DSPControl-aware tests, DSPControl is reset before each instruction and read back afterward.
- For no-DSPControl tests, DSPControl is neither reset nor sampled by the macro. These tests assume either the instruction does not set visible DSPControl bits relevant to the expected output, or that this file is only comparing printed output against reference logs where DSPControl is intentionally omitted.

Operand coverage emphasizes boundary and pattern values: zero, all ones, sign-bit boundaries such as `0x80000000` and `0x7fffffff`, packed alternating byte/halfword patterns such as `0xaaaaaaaa`/`0x55555555`, and pseudo-random mixed values. The same operand table is reused across several instruction families to make differences in instruction semantics visible in output.

## Instruction Groups

### `SHRLV.PH`

Lines 4122-4151 finish the `SHRLV.PH` group. The group started before this chunk, so this chunk only includes the tail cases. Each test uses `TESTDSPINST_RD_RS_RT_NODSPC`, with the shift amount coming from one source register rather than an immediate shift amount. The output is the packed halfword logical right shift result copied from the named destination register.

### `SUBQH.PH` And `SUBQH_R.PH`

Lines 4153-4283 test halving subtract on packed halfwords, first without rounding and then with rounding. Both groups use the no-DSPControl macro, so the observed contract for these tests is destination register output only.

The `_R` form reuses the same operand patterns as the non-rounding form, making output differences attributable to rounding behavior rather than test data differences.

### `SUBQH.W` And `SUBQH_R.W`

Lines 4285-4415 repeat the halving subtract coverage for word-width operands, again with non-rounding and rounding variants. These are also destination-output-only tests. Reusing the same values as the packed halfword groups helps expose whether the instruction is treating the operands as full words rather than packed lanes.

### `SUBU.PH` And `SUBU_S.PH`

Lines 4417-4547 test unsigned packed-halfword subtract and saturating unsigned packed-halfword subtract. These use `TESTDSPINST_RD_RS_RT_DSPC`, so each test resets DSPControl before execution and prints the post-instruction DSPControl value.

The distinction is important: `SUBU.PH` and especially `SUBU_S.PH` may report borrow/saturation/overflow-related effects through DSPControl. This chunk therefore exercises both numeric destination output and control-register side effects.

### `SUBUH.QB` And `SUBUH_R.QB`

Lines 4549-4679 test unsigned halving subtract on packed bytes, without and with rounding. Both groups use no-DSPControl reporting and reuse the same operand table. The byte-lane nature of these instructions makes the repeated bit patterns especially relevant, because values such as `0xffffffff`, `0xaaaaaaaa`, and `0x55555555` exercise all lanes at once.

## Dependencies

This chunk depends on earlier file content for:

- `#include <stdio.h>` for `printf()`.
- Macro definitions for all `TESTDSPINST_*` helpers.
- The opening of `main(int argc, char **argv)`.
- The opening compile-time guard `#if (__mips==32) && (__mips_isa_rev>=2)`.
- The beginning of the `SHRLV.PH` test section, including its banner and initial test cases.

External dependencies:

- GCC-compatible inline assembly syntax.
- A MIPS32 target with ISA revision at least 2 and DSP ASE revision 2 assembler support.
- Runtime execution under real hardware, simulator, or Valgrind MIPS support capable of executing these DSP instructions.
- Reference-output infrastructure outside this chunk, likely Valgrind test expected-output files or harness rules, to decide whether the printed values are correct.

## Risks

- The chunk starts mid-section at line 4122. A merged report must connect these tail `SHRLV.PH` cases to the section banner and earlier test cases in the previous chunk.
- The macro calls encode registers both in instruction strings and macro parameters. If the two ever disagree, the inline assembly clobber list and printed register semantics can become misleading. No mismatch is visible in this chunk.
- DSPControl is sampled only for `SUBU.PH` and `SUBU_S.PH`. If any of the no-DSPControl instruction families also affect DSPControl in a way that the test suite should verify, this chunk will not detect it.
- The manual repetition creates maintenance risk: operand tables are copied across instruction groups, so accidental omissions or one-off value changes are hard to spot without generated comparisons.
- The code is guarded by `#if (__mips==32) && (__mips_isa_rev>=2)`, but DSP ASE availability is asserted through assembler directives and instruction use rather than a separate C preprocessor feature test in this chunk.
- Inline assembly uses hard-coded temporary registers and clobbers. This is appropriate for an architecture test, but it depends on the compiler honoring the clobber list and on no hidden ABI assumptions being violated.

## Unresolved Cross-Chunk References

- The `SHRLV.PH` group begins before line 4122; the banner and initial cases are outside this chunk.
- The macro definitions are outside this chunk and must be included in any full-file understanding of output format and state reset behavior.
- The `main()` opening and most prior instruction families are outside this chunk.
- The expected-output files, build rules, and Valgrind test harness metadata are not visible here, so this chunk cannot confirm how printed output is normalized or compared.
- The compile-time guard begins before this range; this chunk only closes it at line 4680.
