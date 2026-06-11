## `sources/binutils-gdb/sim/testsuite/mips/r2-fpu.s`
- Purpose/config: single MIPS32r2/MIPS64r2 FPU regression assembled for EABI and linked at `0x80010000`; expects `pass`. It checks that `0/0` in single precision yields the pre-R6 quiet-NaN payload `0x7fbfffff`.
- Key symbols/deps/integration/risks: depends on `testutils.inc` for `setup`, `writemsg`, `fail`, `pass`; `DIAG` is the test entry. Coverage is intentionally narrow (`#TODO: More tests?`), so this is mainly a simulator/ISA-format sanity check for qNaN encoding, not broader FPU behavior.

## `sources/binutils-gdb/sim/testsuite/mips/r6-64.s`
- Purpose/config: MIPS64r6 non-FPU instruction test for 64-bit-only R6 opcodes, with separate text/data placement. The `.data` block precomputes expected results for arithmetic, bit ops, PC-relative loads, and LL/SC variants.
- Key symbols/deps/integration/risks: heavy user of `utils-r6.inc` macros such as `r6ck_2dr`, `r6ck_1dr1i`, `fp_assert`; exercises `dmul/dmuh/ddiv/dmod/dalign/dbitswap/dclz/dclo/dlsa/daui/dahi/dati/ldpc/lwupc/lld/scd`. Integration role is ISA conformance against the MIPS sim; risks are reliance on macro correctness and on hand-authored constants/offsets like `-248($3)`, which make this sensitive to layout mistakes.

## `sources/binutils-gdb/sim/testsuite/mips/r6-branch.s`
- Purpose/config: MIPS R6 branch/control-flow test shared by 32-bit and 64-bit R6 targets. It validates branch conditions, compact branches, link-and-branch behavior, and PC-relative jump helpers.
- Key symbols/deps/integration/risks: depends on `testutils.inc` and `utils-r6.inc`; uses `GetPC` and local helpers `Lret`, `LJIALCRET` to verify link semantics by mutating `$ra`/`$10`. Several test blocks are commented out (`BLEC/BGTC/BLEUC/BGTUC`), so branch coverage is incomplete; forbidden-slot and delay semantics are tested elsewhere.

## `sources/binutils-gdb/sim/testsuite/mips/r6-forbidden.s`
- Purpose/config: negative test for R6 forbidden-slot behavior; expected output is an illegal-instruction stop, not `pass`. It distinguishes taken-branch, not-taken-branch, and branch-in-forbidden-slot cases.
- Key symbols/deps/integration/risks: uses only `testutils.inc`; `beqzalc`, `blezc`, and `bc` are arranged so the third case should fault. Integration role is exception-model verification for the simulator; study note is that “success” here means trap text matches the harness expectation, and the file intentionally routes all normal exits to `fail`.

## `sources/binutils-gdb/sim/testsuite/mips/r6-fpu.s`
- Purpose/config: large MIPS64r6 FPU regression covering R6 fused ops, comparisons, rounding/classification, min/max families, select ops, and `bc1eqz/bc1nez`. It starts with the R6 qNaN-format check (`0x7fc00000`, IEEE-754-2008 style).
- Key symbols/deps/integration/risks: driven almost entirely by `utils-r6.inc` macros `r6ck_2s/2d/3s/3d` plus `fp_assert`; tests both scalar single and double encodings as raw bit patterns. This is a core simulator conformance file, but it is macro-heavy and data-driven, so bugs in expected bit patterns or in doubleword lane extraction (`mfhc1/mfc1`) can invalidate many cases at once.

## `sources/binutils-gdb/sim/testsuite/mips/r6-llsc-dp.s`
- Purpose/config: MIPS64r6 paired load-linked/store-conditional test for doubleword pairs (`lldp/scdp`) and word pairs (`llwp/scwp`). Data is aligned to 16 bytes and followed by an endian marker (`end_check`).
- Key symbols/deps/integration/risks: uses `checkpair_dword`, `checkpair_qword`, and `check32` from included utilities to validate both reservation success and written memory image. Integration role is LL/SC pair semantics and endianness handling; risk is that correctness depends on the helper macros’ endian-dispatch logic, not just the instructions under test.

## `sources/binutils-gdb/sim/testsuite/mips/r6-llsc-wp.s`
- Purpose/config: 32-bit R6 paired LL/SC coverage for `llwp/scwp` only, with 8-byte alignment and minimal fixture data. Expected outcome is plain `pass`.
- Key symbols/deps/integration/risks: same utility pattern as the 64-bit variant but only checks dword-pair paths. This is a focused simulator regression for paired-word atomics; coverage omits failure cases and reservation loss scenarios.

## `sources/binutils-gdb/sim/testsuite/mips/r6-removed.s`
- Purpose/config: negative test ensuring R6-removed instructions are rejected and trigger the reserved-instruction trap text. It should never reach `fail` if `removed_instr` expands correctly.
- Key symbols/deps/integration/risks: depends on `r6-removed.inc`, which is not shown here, so the concrete opcode coverage is outside this prompt. Integration role is assembler/simulator invalid-instruction enforcement; main study note is that this file is only the harness wrapper around the included instruction list.

## `sources/binutils-gdb/sim/testsuite/mips/r6.s`
- Purpose/config: shared MIPS32r6/MIPS64r6 non-FPU regression for core R6 integer and PC-relative instructions. `.data` provides fixtures for `lwpc`, `ll/sc`, and address-relative loads.
- Key symbols/deps/integration/risks: relies on `utils-r6.inc` helpers for one-, two-, and immediate-operand checks and on `GetPC` for `addiupc/auipc/aluipc` validation. Coverage includes `mul/muh/mulu/muhu/div/mod/divu/modu/lsa/aui/seleqz/selnez/align/bitswap/clz/clo`; risks are hand-coded expected constants and address arithmetic assumptions around linker placement.

## `sources/binutils-gdb/sim/testsuite/mips/sanity.s`
- Purpose/config: minimal all-machine MIPS smoke test that just boots, prints a message, and passes. It validates the harness and simulator monitor path more than ISA semantics.
- Key symbols/deps/integration/risks: depends only on `testutils.inc`. Useful as a baseline when deeper tests fail, but offers no instruction-level coverage beyond setup/jump/write/exit paths.

## `sources/binutils-gdb/sim/testsuite/mips/testutils.inc`
- Purpose/config: core MIPS simulator harness macros. `setup` emits `_start`, `_pass`, `_fail`, and `_dowrite`; `exit` uses `break 0x3ff`, and `_dowrite` embeds a simulator-specific reserved instruction opcode for writes.
- Key symbols/deps/integration/risks: important helpers are `writemsg`, `check32/64`, `checkpair_*`, and endian-aware `checkpair_xendian`; these underpin most MIPS tests in this subset. Main risk is tight coupling to `sim/mips/interp.c` monitor behavior and reserved-opcode encoding, so harness breakage can masquerade as ISA regressions.

## `sources/binutils-gdb/sim/testsuite/mips/utils-dsp.inc`
- Purpose/config: macro library for MIPS DSP ASE tests, centered on setting DSP control state, executing one instruction, and asserting result/control-register effects. It abstracts both GPR-result ops and accumulator-based ops.
- Key symbols/deps/integration/risks: `dsp_assert` is the primitive; higher-level macros like `dspck_dstio`, `dspck_astio`, `dspck_wrdsp`, `dspck_bposge32` encode common verification patterns. Integration role is test compression for DSP suites; risk is large clobber sets (`$4-$7`, `$ac*`) and broad macro surface, which can hide operand-order or flag-mask mistakes.

## `sources/binutils-gdb/sim/testsuite/mips/utils-fpu.inc`
- Purpose/config: shared MIPS FPU utility macros for enabling the FPU, loading literal FP values, and manipulating/checking FP condition codes via `cfc1/ctc1`. It treats raw encodings and condition-code bits explicitly.
- Key symbols/deps/integration/risks: `enable_fpu`, `ld_fp_*`, `clrset_fp_cc`, `get_fp_cc`, `ck_fp_cc`, `ckm_fp_cc` are the main entry points. This integrates with FPU suites by making control-state assertions reproducible; risk is direct CP0/CP1 state mutation and somewhat non-obvious bit packing for condition-code fields.

## `sources/binutils-gdb/sim/testsuite/mips/utils-mdmx.inc`
- Purpose/config: MDMX helper layer built on `utils-fpu.inc`. It enables MDMX (`Status.MX`) and provides load/check helpers for `.ob` vector-like data and accumulator triples.
- Key symbols/deps/integration/risks: `enable_mdmx`, `ld_ob`, `ck_ob`, `ld_acc_ob`, `ck_acc_ob` are the key macros. Integration role is specialized support for MDMX tests; risk is dependence on FR=1 FPU mode and on `wacl/wach/rac*` behavior, so failures may come from enablement or state-format issues rather than arithmetic itself.

## `sources/binutils-gdb/sim/testsuite/mips/utils-r6.inc`
- Purpose/config: compact assertion and operand-loading helpers for MIPS R6 suites, including integer, 64-bit, float, and double checks. It also provides the `GetPC` helper used by PC-relative instruction tests.
- Key symbols/deps/integration/risks: central macros are `fp_assert`, `r6ck_1r/2r/2dr/...`, `r6ck_2s/2d/3s/3d`; double checks emulate `dmfc1` with `mfhc1`/`mfc1`. This file is the backbone of all visible R6 tests; risk is that one macro bug fans out widely across many test files.

## `sources/binutils-gdb/sim/testsuite/mn10300/pass.s`
- Purpose/config: trivial mn10300 smoke test using the local `start`/`pass` macros. It checks that the simulator reaches user code and exits cleanly.
- Key symbols/deps/integration/risks: entirely dependent on `mn10300/testutils.inc`. Valuable only as harness validation; no ISA edge coverage.

## `sources/binutils-gdb/sim/testsuite/mn10300/testutils.inc`
- Purpose/config: mn10300 test harness macros for `start`, `pass`, `fail`, and `exit`, using `syscall` numbers directly. `start` materializes a simple local stack object and points `sp` at it.
- Key symbols/deps/integration/risks: output paths use trap function 5 and exit uses trap 1. Integration role mirrors the MIPS harness but via OS/syscall ABI; risk is reliance on exact simulator syscall conventions and on inline `.data` inside macros.

## `sources/binutils-gdb/sim/testsuite/moxie/pass.s`
- Purpose/config: minimal Moxie startup/pass smoke test. It verifies the simulator does not die before executing user code.
- Key symbols/deps/integration/risks: depends only on `moxie/testutils.inc`. No meaningful instruction semantics beyond trap/harness flow.

## `sources/binutils-gdb/sim/testsuite/moxie/testutils.inc`
- Purpose/config: Moxie macros for `start`, `pass`, `fail`, `exit` using `swi` trap numbers. `start` only defines `_start`, reflecting a very small runtime contract.
- Key symbols/deps/integration/risks: `pass`/`fail` write a 5-byte string and then exit with `0`; notably `fail` does not use a nonzero exit code. Integration role is test harness plumbing; that exit-code choice is a study risk if higher-level automation relies only on process status.

## `sources/binutils-gdb/sim/testsuite/msp430/add.s`
- Purpose/config: MSP430 arithmetic sanity check for `add` plus condition-branch behavior (`jne/jlo/jhs`). It confirms the result is exactly `33`.
- Key symbols/deps/integration/risks: uses `start`, `pass`, `fail` from the MSP430 harness. Small but useful because it exercises both arithmetic and signed/unsigned branch interpretation.

## `sources/binutils-gdb/sim/testsuite/msp430/mpyull_hwmult.s`
- Purpose/config: MSP430 hardware-multiplier regression for unsigned widening 32x32->64 multiplication, targeting both classic 32-bit and F5-series register maps. It checks `0xffff_fffc * 2 = 0x1fffffff8` by inspecting result registers.
- Key symbols/deps/integration/risks: important configuration is the explicit `.set` register addresses for both multiplier blocks; the test uses memory-mapped `MOV.W`/`CMP.W`. Integration role is peripheral-model validation inside the simulator; risk is hardware-model/address-map specificity rather than core CPU logic.

## `sources/binutils-gdb/sim/testsuite/msp430/rrux.s`
- Purpose/config: verifies `rrux.w` behavior, specifically that it acts like `rrc` with the ZC bit semantics overriding a pre-set carry. Expected transformed value is `16 -> 8`.
- Key symbols/deps/integration/risks: uses `setc` to make the edge case observable. This is a narrow semantic regression for a synthesized/derived instruction path.

## `sources/binutils-gdb/sim/testsuite/msp430/testutils.inc`
- Purpose/config: MSP430 harness with startup, syscall wrappers, and ROM-vs-RAM-aware `pass`/`fail` output. `__pass/__fail` deliberately use `__romdatastart` because no startup copies `.data` from LMA to VMA.
- Key symbols/deps/integration/risks: `start`, `system_call`, `write`, `exit`, `pass`, `fail` are the main interface. The ROM/LMA comment is the key study note: many test assumptions depend on running without CRT/data relocation, so address handling is intentionally “cheated.”

## `sources/binutils-gdb/sim/testsuite/or1k/add.S`
- Purpose/config: comprehensive OpenRISC add-family regression for `l.add`, `l.addc`, `l.addi`, `l.addic`, including carry/overflow behavior and range exceptions when `SPR_SR_OVE` is enabled. Output is a structured report stream, not just pass/fail.
- Key symbols/deps/integration/risks: depends on `or1k-asm-test-helpers.h` macros like `TEST_INST_FF_I32_I32/I16`, and defines a range-exception handler that patches the faulting instruction to `l.nop`. Integration role is ALU/status-register conformance; risk is that exception verification is indirect and assumes patch-and-retry semantics.

## `sources/binutils-gdb/sim/testsuite/or1k/adrp.S`
- Purpose/config: tests `l.adrp` against both symbols and immediates, with data deliberately placed at `.org 0x10000` to make page calculations visible. It reports the current PC and symbol address as references.
- Key symbols/deps/integration/risks: built on the standard OR1K environment plus direct `ha/lo` relocation usage. Good study file for page-relative address semantics; risk is that expected values are layout-sensitive and tied to assembler/linker placement.

## `sources/binutils-gdb/sim/testsuite/or1k/and.S`
- Purpose/config: verifies `l.and` and `l.andi` across representative masks while forcing `SPR_SR_OVE` on to ensure logical ops do not spuriously trap. Results are emitted via generic instruction-report helpers.
- Key symbols/deps/integration/risks: entirely driven by `TEST_INST_I32_I32/I16` helpers from `or1k-asm-test-helpers.h`. Integration role is pure logical-op/flag-stability coverage; immediate tests also exercise 16-bit operand handling.

## `sources/binutils-gdb/sim/testsuite/or1k/basic.S`
- Purpose/config: broad OpenRISC smoke/integration test covering register arithmetic before stack setup, RAM read/write paths, arithmetic/logical/shift ops, flag-setting instructions, jumps/branches, `rfe`, `movhi`, and `cmov`. It uses `STANDARD_TEST_HEADER/BODY` separately because it needs early pre-stack checks.
- Key symbols/deps/integration/risks: depends on `or1k-asm-test-env.h`; important study points are the early `r1` destructive test, manual RAM address usage (`FIRST_RAM_ADDR`), and heavy use of delay-slot wrappers. This is high-value integration coverage, but it is dense and can conflate memory, flag, and control-flow failures.

## `sources/binutils-gdb/sim/testsuite/or1k/div.S`
- Purpose/config: tests signed `l.div` and unsigned `l.divu`, including rounding cases, divide-by-zero flags, and range exceptions under `SPR_SR_OVE`. Like other OR1K arithmetic tests, it patches trapping instructions to `l.nop`.
- Key symbols/deps/integration/risks: uses `TEST_INST_I32_I32` and explicit exception-vector setup. Division-by-zero semantics are a key integration contract here: signed divide sets overflow, unsigned divide sets carry; study note is that exception behavior is simulator-specific and encoded in the helper/report stream.

## `sources/binutils-gdb/sim/testsuite/or1k/ext.S`
- Purpose/config: targeted test for byte/halfword/word extension instructions `l.extbs/extbz/exths/exthz/extws/extwz`. It validates both preserved low bits and expected high-bit fill behavior.
- Key symbols/deps/integration/risks: local macros `CHECK_EXT`, `CHECK_MOVE`, and the `CHECK_HIGH*` wrappers encode the validation strategy and branch to `ext_fail` on mismatch. Integration role is sign/zero-extension correctness; risk is only shallow on control flow, but very clear for data-path debugging.

## `sources/binutils-gdb/sim/testsuite/or1k/find.S`
- Purpose/config: exercises `l.ff1` and `l.fl1` over a small operand set to verify least/most-significant one-bit search semantics. Output prints operand/result pairs with blank-line separators.
- Key symbols/deps/integration/risks: local `TEST_FIND` wraps reporting and execution; depends on the standard OR1K environment. Coverage is concise and readable, but limited to a handful of patterns and does not explore undefined/high-latency corner cases.

## `sources/binutils-gdb/sim/testsuite/or1k/flag.S`
- Purpose/config: dedicated correctness matrix for all `l.sf*` compare/set-flag instructions, both register and immediate forms, across signed and unsigned interpretations. It exits only on first failure.
- Key symbols/deps/integration/risks: local macros like `SHOULD_BE_LESS_THAN_SIGNED`, `SHOULD_BE_EQUAL_I`, `SHOULDNT_BE_SET` encode expected `SPR_SR_F` behavior; constants document tricky immediate sign-extension cases (`0x8000`, `0xffff`). Integration role is compare/flag semantics; this is a high-study-value file because it documents intended ordering rules very explicitly.

## `sources/binutils-gdb/sim/testsuite/or1k/fpu-unordered.S`
- Purpose/config: small OR1K single-precision unordered-compare regression. It loads `pi` and `e`, synthesizes a NaN via `0/0`, and checks `lf.sfuge.s`, `lf.sfun.s`, and `lf.sfueq.s` through the flag bit.
- Key symbols/deps/integration/risks: depends on the reporting helpers and direct `SPR_SR_F` reads. Integration role is FPU compare/NaN behavior; risk is minimal coverage outside unordered comparisons and NaN synthesis.

## `sources/binutils-gdb/sim/testsuite/or1k/fpu.S`
- Purpose/config: OR1K single-precision FPU smoke/integration test covering int/float conversion, divide, multiply, remainder, compare-to-flag, and floating-point exception handling. The exception vector patches `lf.div.s` faults by replacing the faulting instruction with `l.nop`.
- Key symbols/deps/integration/risks: uses `SPR_FPCSR` enablement and `REPORT_EXCEPTION`; notable sequence is enabling divide-by-zero trapping before `div0`. This is useful for simulator FPU pipeline/state testing, but exception handling is intentionally crude and not safe for branch-delay-slot scenarios.

## `sources/binutils-gdb/sim/testsuite/or1k/fpu64a32-unordered.S`
- Purpose/config: OR1K double-precision unordered compare test for the 64-bit-FPU-on-32-bit-register ABI style, with doubles split across register pairs. It validates NaN-driven unordered flag behavior.
- Key symbols/deps/integration/risks: uses paired-register forms like `lf.sub.d r16,r18, ...` and reports both halves of loaded doubles/NaN. Integration role is paired-register FPU compare semantics; risk is dependence on exact register-pair conventions and helper visibility rather than broad arithmetic coverage.

## `sources/binutils-gdb/sim/testsuite/or1k/fpu64a32.S`
- Purpose/config: double-precision FPU smoke test for paired-register OR1K, covering int<->double conversion, add/sub, mul/div, compare-to-flag, and divide-by-zero exception handling. Test data includes `pi`, `e`, and a 64-bit integer-like payload.
- Key symbols/deps/integration/risks: relies on the same exception-patching pattern as `fpu.S`, but for `lf.div.d`; uses raw register-pair reporting to validate encodings. Good integration coverage for 64-bit data paths on a 32-bit core model; risk is that half-ordering bugs can be hard to localize from report streams alone.

## `sources/binutils-gdb/sim/testsuite/or1k/jump.S`
- Purpose/config: register-indirect jump regression for `l.jalr` and `l.jr`, including an invalid use of `r9` as destination. It hand-assembles the opcode word to bypass assembler operand checks.
- Key symbols/deps/integration/risks: local `TEST_JUMP` macro fabricates the instruction word and reports whether control reached the target and whether an exception handler patched the instruction. This is simulator/decoder focused; unaligned-target cases are explicitly deferred because the sim lacks unaligned access support.

## `sources/binutils-gdb/sim/testsuite/or1k/load.S`
- Purpose/config: extensive OR1K load/store regression for word/byte/halfword loads (signed and unsigned) and stores, using both forward and backward offsets. It includes both `.rodata` fixtures and writable `.data` buffers.
- Key symbols/deps/integration/risks: local `TEST_LW` drives many cases; study points are endianness-visible byte/halfword expectations and backward-offset store patterns into `buffer2..buffer4`. Multiple `TODO`s note missing unaligned-access coverage, so this is strong aligned-memory coverage only.

## `sources/binutils-gdb/sim/testsuite/or1k/mac.S`
- Purpose/config: very large OpenRISC MAC-unit regression covering `l.mac`, `l.maci`, `l.macrc`, and `l.msb` across positive/negative operand combinations and seeded accumulator states. It inspects both `SPR_MACHI` and `SPR_MACLO`.
- Key symbols/deps/integration/risks: local helpers `TEST_MAC`, `TEST_MACI`, `TEST_MACRC`, `TEST_MSB` set SPR state, execute, and report results. Integration role is MAC datapath/status validation; the main risk is sheer density and duplication, which makes maintenance/error-auditing harder even though coverage is broad.

## `sources/binutils-gdb/sim/testsuite/or1k/mfspr.S`
- Purpose/config: validates `l.mfspr` and `l.mtspr` address calculation by targeting `SPR_MACLO` via different register/immediate decompositions. The comments explicitly distinguish correct address formation by addition versus a broken OR-based implementation.
- Key symbols/deps/integration/risks: `TEST_MFSPR` and `TEST_MTSPR` use `l.macrc`/`l.maci` to clear/set `MACLO` and then read/write through SPR instructions. This is a very targeted decoder/instruction-format regression with strong diagnostic value.

## `sources/binutils-gdb/sim/testsuite/or1k/mul.S`
- Purpose/config: full multiply-family regression for `l.mul`, `l.muli`, and `l.mulu`, covering signed/unsigned carry and overflow rules plus `SPR_SR_OVE` range-exception behavior. The report format mirrors the add/div/sub suites.
- Key symbols/deps/integration/risks: depends on generic instruction helpers and a range-exception vector that patches the faulting instruction to `l.nop`. Good study file for OR1K’s nontrivial distinction between overflow and carry under signed vs unsigned multiply; risk is again indirect exception validation.

## `sources/binutils-gdb/sim/testsuite/or1k/or.S`
- Purpose/config: logical OR regression for `l.or` and `l.ori`, run with `SPR_SR_OVE` forced on to prove no false exceptions. Immediate forms also check 16-bit zero-extended operand use.
- Key symbols/deps/integration/risks: driven by `TEST_INST_I32_I32/I16`. It integrates as a basic ALU/logical sanity suite; risks are low, but it mostly validates result bits rather than any broader machine state.

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test-env.h`
- Purpose/config: standard OR1K test environment macros. `STANDARD_TEST_HEADER` installs `_start` in `.exception_vectors`, clears `r0`, and jumps to `test_startup`; `STANDARD_TEST_BODY` sets the stack, clears BSS, calls `start_tests`, and exits.
- Key symbols/deps/integration/risks: depends on `or1k-asm.h` and `or1k-asm-test.h`; `STANDARD_TEST_ENVIRONMENT` composes header/body but leaves room for pre-stack code injection. This file is the runtime backbone for nearly every OR1K test, so startup/section-layout bugs here have wide blast radius.

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test-helpers.h`
- Purpose/config: shared OpenRISC assertion/report helpers layered on the core environment. It standardizes exception detection by checking whether a faulting instruction address now contains `l.nop`.
- Key symbols/deps/integration/risks: critical macros are `REPORT_EXCEPTION`, `TEST_INST_FF_I32_I32/I16`, `TEST_INST_I32_I32/I16`, and `CHECK_CARRY_AND_OVERFLOW_NOT_SET`. Integration role is cross-suite result normalization; risk is that “exception happened” is inferred from self-modifying handler behavior, not from an explicit exception code.

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm-test.h`
- Purpose/config: architecture-level OR1K macro library: register aliases, immediate loads, SPR access, SR flag manipulation, stack helpers, simulator `l.nop` conventions, reporting primitives, calls/returns, and BSS clearing. It is the lowest-level visible test-support layer.
- Key symbols/deps/integration/risks: especially important are `LOAD_IMMEDIATE`, `SET_SPR_SR_FLAGS`, `REPORT_REG_TO_CONSOLE`, `REPORT_BIT_TO_CONSOLE`, `CALL`, `RETURN_TO_LINK_REGISTER_R9`, and `CLEAR_BSS`. The study note is that many higher-level tests depend on simulator-specific `l.nop` side channels (`nop 1/2/4`), so this is both ABI and simulator-contract code.

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm.h`
- Purpose/config: delay-slot abstraction header. It defines `OR1K_DELAYED` and `OR1K_DELAYED_NOP` differently for `__OR1K_NODELAY__`, `__OR1K_DELAY__`, and `__OR1K_DELAY_COMPAT__`, and errors out if none is set.
- Key symbols/deps/integration/risks: this header controls the emitted instruction order for virtually every branch/jump helper in the OR1K suite. High integration importance: wrong compile-time mode changes control-flow semantics across the whole testsubset.

## `sources/binutils-gdb/sim/testsuite/or1k/ror.S`
- Purpose/config: exercises `l.ror` and `l.rori` with zero, common shift counts, and oversized counts to confirm masking behavior. Results are printed directly rather than asserted in-file.
- Key symbols/deps/integration/risks: local `TEST_ROR`/`TEST_RORI` macros only report; the expected values live in the `.exp`-style output directives. Integration role is rotate semantics and shift-count masking; risk is that failures are caught by harness diffing, not by local control flow.

## `sources/binutils-gdb/sim/testsuite/or1k/shift.S`
- Purpose/config: comprehensive shift regression for `l.sll/slli`, `l.sra/srai`, and `l.srl/srli`, including masking of large shift counts and signed vs unsigned right-shift behavior. It also asserts that carry/overflow stay clear after shifts.
- Key symbols/deps/integration/risks: local `TEST_SHIFT`/`TEST_SHIFT_I` use `CHECK_CARRY_AND_OVERFLOW_NOT_SET`; `SPR_SR_OVE` is set globally to ensure shifts do not falsely raise exceptions. This is strong bit-manipulation coverage and a good study companion to `ror.S`.

## `sources/binutils-gdb/sim/testsuite/or1k/spr-defs.h`
- Purpose/config: constant definitions for OpenRISC SPR groups, individual register numbers, and SR bit masks. It is pure configuration/data, not executable logic.
- Key symbols/deps/integration/risks: heavily used constants include `SPR_SR_*`, `SPR_EPCR_BASE`, `SPR_FPCSR`, `SPR_MACLO`, `SPR_MACHI`, and the group base formulas. Integration role is fundamental naming/numbering for all OR1K tests; mistakes here would systematically corrupt many suites.

## `sources/binutils-gdb/sim/testsuite/or1k/sub.S`
- Purpose/config: regression for `l.sub`, focused on carry vs overflow semantics across signed/unsigned-looking operand pairs and range exceptions when overflow trapping is enabled. Like other arithmetic suites, output is structured diagnostic data.
- Key symbols/deps/integration/risks: uses the common `TEST_INST_FF_I32_I32` helper and a range-exception handler that patches the trapping instruction. High study value because subtraction flag semantics are subtle and the comments document intended behavior case by case.

## `sources/binutils-gdb/sim/testsuite/or1k/xor.S`
- Purpose/config: logical XOR regression for `l.xor` and `l.xori`, again with `SPR_SR_OVE` set to prove logical instructions do not spuriously trap. Operand choices mirror the `and`/`or` suites.
- Key symbols/deps/integration/risks: depends on generic instruction helpers and output diffing. Immediate cases also expose operand-width/sign-extension behavior in the encoded instruction path.

## `sources/binutils-gdb/sim/testsuite/pru/add.s`
- Purpose/config: PRU arithmetic smoke test for `add` plus conditional branches `qbne/qblt/qbgt`. It verifies exact equality to `33` and signed/ordered branch outcomes around that result.
- Key symbols/deps/integration/risks: depends on local `testutils.inc` via `start/pass/fail`; control flow intentionally includes an unreachable `fail` between labels to catch bad jumps. Good minimal PRU simulator sanity test, but not broad coverage.
