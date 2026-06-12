# Chunk Research: chunk_35d0a7e8b48f_0001

Source: `sources/valgrind/none/tests/arm/v6intThumb.c`
Line range: 1-4026

## Scope

This chunk covers the prologue and first 4026 lines of a Valgrind ARM Thumb instruction exerciser. It defines the inline-assembly test harness, an inactive historical `old_main`, and the first large part of the live `main`. The live range starts with 16-bit Thumb data-processing tests, then moves into 32-bit Thumb-2 immediate and shifted-register arithmetic/logical tests. The chunk ends inside the active `AND{S}.W Rd, Rn, Rm, {shift}` test group, so `main` is not complete in this chunk.

## APIs And Entry Points

- `gen_cvin(int cvin)` maps a small carry/overflow selector into CPSR flag bits. It always sets the N and Z input bits and conditionally sets C and V from `cvin & 2` and `cvin & 1`.
- Macro APIs form the real test framework:
  - `TESTINST1` and `TESTINST1x` run one-register instructions, optionally initializing the destination register first.
  - `TESTINST2` and `TESTINST2x` run two-register or register-plus-immediate forms; `TESTINST2` initializes the destination to `0x55555555` before executing so partial writes are visible.
  - `TESTINST3` and `TESTINST4` initialize two or three source registers, execute the instruction string, read a destination register, read CPSR, and print inputs plus observed result.
  - `TESTINST4_2OUT` supports instructions with two destination registers, such as long multiply/accumulate forms.
  - `TESTINSTPCMISALIGNED`, `TESTINSTPCMISALIGNED_2OUT`, and `TESTINSTPCMISALIGNED_DWORDOUT` build inline literal pools after a Thumb instruction and check PC-relative/misaligned literal loads, including VFP `vldr d0`.
  - `NOCARRY`, `TESTCARRY`, and `TESTCARRYEND` wrap tests with either one `cv = 0` case or four CPSR C/V input combinations.
- `old_main(void)` is a static helper containing older ARM/Thumb tests, but it is not called by the live `main` in this chunk.
- `main(void)` is the live entry point. Within this line range it exercises:
  - 16-bit Thumb `cmp`, `cmn`, `tst`, `negs`, `mvns`, `orrs`, `ands`, `eors`, `muls`, `bics`, `adcs`, `sbcs`, zero/sign extension, variable shifts/rotates, high-register `add`/`cmp`/`mov`, small-immediate add/sub/cmp/mov, and immediate shifts.
  - 32-bit Thumb-2 immediate forms for `add/adds`, `addw`, `cmp`, `cmn`, `tst`, `teq`, `sub/subs`, `subw`, `rsb/rsbs`, `adc/adcs`, `sbc/sbcs`, `and/ands`, `orr/orrs`, `eor/eors`, `bic/bics`, and `orn/orns`.
  - 32-bit shifted-register forms for `add/adds`, `sub/subs`, `rsb/rsbs`, `adc/adcs`, `sbc/sbcs`, and the beginning of `and/ands`.

## Control Flow

- Execution is mostly straight-line generated C/assembly. Each printed heading marks a group, followed by repeated macro invocations over chosen operand values and CPSR inputs.
- Each test macro expands to a scoped block with local `out`/`cpsr` variables, inline `__asm__ volatile`, and a `printf`.
- The inline assembly flow is consistent:
  - Set CPSR flags with `msr cpsr_fs, gen_cvin(...)`.
  - Move C operands into named ARM registers.
  - Execute the instruction string passed to the macro.
  - Move the observed destination register(s) back to C variables.
  - Read CPSR with `mrs`.
  - Print the instruction text, relevant input values, output value(s), masked CPSR bits, and decoded `N/Z/C/V` flag characters.
- The `TESTCARRY` loops multiply coverage by four for C/V input combinations. Many arithmetic and logical groups use this even where some operations ignore incoming carry, so the output documents flag preservation behavior.
- Several blocks in `old_main` are disabled with `#if 0`, including ROR/barrel-shifter variants, flag-setting multiply variants, long accumulate variants, some extension variants, and PLD/PLDW smoke tests.
- A disabled `#if 0` placeholder block in live `main` contains fake `xxx/xxxs.w` shifted-register tests. It is intentionally not compiled, then live execution resumes with `AND{S}.W`.

## State And Data Model

- There is no persistent application state. State is CPU architectural state controlled and sampled per test case:
  - general-purpose registers selected by macro arguments, most often `r0`-`r3` and later `r1`-`r3`;
  - high registers such as `r5`, `r9`, and `r12` for high-register Thumb encodings;
  - CPSR flag bits, especially N, Z, C, and V;
  - VFP scalar registers `s0`/`s1` through `d0` in the PC-relative `vldr` helper.
- Operand data is literal `unsigned int` test vectors embedded directly at macro call sites. Values cover zero, one, all ones, sign-bit boundaries (`0x80000000`, `0x7fffffff`), selected constants (`0x31415927`, `0x27181728`, `0x97181728`), and immediate encoding edge cases.
- For shifted-register 32-bit groups, the data model is a cross-product of:
  - flag-setting and non-flag-setting variants;
  - shift kinds `lsl`, `lsr`, `asr`;
  - shift amounts `0`, `1`, `15`, and `31`;
  - arithmetic edge-case operand pairs.
- Output is the observable contract: formatted text on stdout is the expected comparison surface for the Valgrind test.

## Dependencies

- C library dependency is only `<stdio.h>` for `printf`.
- The code depends heavily on GCC/Clang-style GNU C inline assembly, macro stringification, register clobbers, and ARM-specific assembler syntax.
- Build target is ARM Thumb/Thumb-2 with instructions suitable for Cortex-A8/ARMv6T2-or-newer style integer coverage. The file header suggests `gcc -O -g -Wall -mcpu=cortex-a8`.
- The inline assembly uses privileged/special-register instructions such as `msr cpsr_fs` and `mrs cpsr`, `.thumb`, `.syntax unified`, `.align`, local labels, literal `.word` data, and VFP `vmov`/`vldr`.
- The file is part of Valgrind's `none/tests/arm` test corpus, so external test harness expectations, reference output files, and build-system conditionals are outside this chunk.

## Risks And Edge Cases

- The macros clobber hard-coded registers named by macro parameters. Any compiler constraint mistake can corrupt live compiler temporaries; early-clobber outputs and explicit clobber lists are essential here.
- `TESTINST3` is also used for compare/test instructions that do not write a normal destination. Those calls pass a "fake" destination register to read back after execution; consumers must not interpret `rd` as a compare result for those instructions.
- `gen_cvin` always sets input N and Z, so tests focus on how instructions overwrite or preserve flags from a non-neutral starting CPSR state. This is intentional but can surprise readers expecting all flags to start clear.
- `msr cpsr_fs` and CPSR flag manipulation may not be accepted or behave identically in every ARM execution mode/toolchain configuration.
- PC-relative misalignment helpers depend on assembler layout, `.align` behavior, Thumb state, local label uniqueness through macro-provided labels, and the literal pool contents embedded in the macro.
- The disabled `old_main` still contributes compile-time macro coverage and maintenance burden, but its behavioral output is irrelevant unless called later or manually re-enabled.
- Many tests use signed-looking constants such as `-1` as `unsigned int` operands. The intent is bit-pattern testing, not C signed arithmetic.
- The chunk boundary interrupts an active `TESTCARRY` loop in `AND{S}.W`; analyzing this chunk alone cannot determine where that loop ends or what following logical groups execute.

## Unresolved Cross-Chunk References

- Lines after 4026 continue the active `AND{S}.W Rd, Rn, Rm, {shift}` group. The `TESTCARRYEND` for that group, later test groups, and `main`'s final `return` are outside this chunk.
- Because `main` is incomplete here, the complete stdout sequence and final coverage of Thumb-2 logical/bit-manipulation/multiply/reversal/no-op tests must be confirmed in later chunks.
- External Valgrind test metadata, expected-output baselines, and makefile/platform gating are not visible in this source chunk.
- The exact reason some blocks are disabled with `#if 0` is only partially inferable from nearby comments; any historical bug references or architecture-support rationale are outside this chunk.
