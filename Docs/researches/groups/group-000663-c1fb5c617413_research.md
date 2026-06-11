## `sources/binutils-gdb/sim/testsuite/h8300/shar.s`
- Purpose: exhaustive H8 `shar` regression covering arithmetic right shift on byte/word/long operands, both single-bit and immediate-count forms, with H8SX-only memory addressing variants.
- Important symbols/configuration: `sim_cpu` gates ISA variants; `byte_dest`, `word_dest`, `long_dest` are mutable fixtures; labels follow `shar_<size>_<mode>_<count>`. Commented `;;; .word/.long` lines document expected encodings.
- Dependencies/integration: relies heavily on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for machine setup, CCR assertions, register pattern setup, and fail/pass exits. Exercises assembler, linker target selection, and simulator execution/flag behavior together.
- Risks: repeated hand-written blocks make copy/paste mistakes likely; some checks already look suspicious (`test_gr_a5a5 2` duplicated where `1` is expected in some abs cases). Memory fixtures are reset manually after each mutation, so a missed reset can cascade failures.
- Study notes: good reference for H8SX addressing syntax (`@er0+`, `@-er0`, `@(disp:16,er0)`, `@sym:32`) and for expected CCR semantics of arithmetic right shift preserving sign.

## `sources/binutils-gdb/sim/testsuite/h8300/shll.s`
- Purpose: validates logical left shift (`shll`) for register destinations across 8/16/32-bit widths, including H8SX-only larger immediates and register-count forms.
- Important symbols/configuration: only register forms are covered here; `sim_cpu` controls availability of word/long ops and H8SX-only counts like `#4`, `#8`, `#16`, plus `reg8` shift counts.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) macros for CCR and register assertions; serves as a concise ISA/flags sanity suite compared with `shar.s`/`shlr.s`.
- Risks: no memory-destination coverage here, so it does not validate encoder/simulator behavior for addressing modes. One encoding comment is missing `0x` (`;;; .word 1030`), which weakens disassembly cross-checking.
- Study notes: expected results show that `shll` updates `N/Z/C` based on logical shift output, not arithmetic sign rules; register-count tests also verify count-source register preservation.

## `sources/binutils-gdb/sim/testsuite/h8300/shlr.s`
- Purpose: broad regression for logical right shift (`shlr`) across byte/word/long sizes, with register and H8SX memory-destination/addressing-mode variants, plus H8SX 5-bit immediate forms.
- Important symbols/configuration: `byte_dest`, `word_dest`, `long_dest` back memory tests; H8SX-only cases include `#4`, `#8`, `#16`, register-count, and immediate-width syntax like `#15:5`/`#31:5`.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); commented opcode words make this useful for assembler encoding validation as well as simulator semantic checks.
- Risks: very repetitive file, so maintenance errors are easy; some sections repeat the same register check index twice. Because memory contents are mutated in place, local reset correctness matters.
- Study notes: contrasts cleanly with `shar.s`: logical right shift clears sign-extension behavior, so `N` usually clears except when enough left-over high bits remain zero/nonzero after larger-width shifts.

## `sources/binutils-gdb/sim/testsuite/h8300/stack.s`
- Purpose: stack/control-flow validation for H8 push/pop, `bsr`, `jsr`, `trapa`, and H8SX `rts/l`, checking both data movement and architectural side effects.
- Important symbols/configuration: `stack`/`stacktop` fixture is sized differently for 16-bit `h8300` vs 32-bit variants; sections `push_w/pop_w`, `push_l/pop_l`, `_bsr`, `_jsr`, `_trapa`, `_rtsl`; `trap_handler` and `rtsl*_func` are local helpers.
- Dependencies/integration: requires [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc). Integrates simulator memory/stack behavior, subroutine return linkage, exception entry/return (`rte`), and H8SX multi-register return-restore encoding.
- Risks: several `r7` checks for plain `h8300` are marked `FIXME`, so 16-bit SP validation is incomplete. Trap test writes a handler address directly to vector `@0x2c`, which assumes simulator vector layout.
- Study notes: useful file for ABI-adjacent behavior. `rts/l` tests specifically show register-save convention encoded in the instruction itself, not just generic `rts`.

## `sources/binutils-gdb/sim/testsuite/h8300/stc.s`
- Purpose: verifies `stc` stores from control registers (`ccr`, `exr`, H8SX `sbr`/`vbr`) into registers and memory via multiple addressing forms.
- Important symbols/configuration: twelve `byte_dest*` slots record memory writes; `sim_cpu` gates `exr` availability on `h8300s`/`h8sx` and `sbr`/`vbr` on `h8sx`. `check_results` consolidates post-store validation.
- Dependencies/integration: paired conceptually with `ldc`; depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for setup and assertions. This is both assembler syntax coverage and simulator privileged-register movement coverage.
- Risks: some comments are inconsistent (`postinc dest` for `@er1`, `disp16 dest` on a `disp32` case). `stc exr, @er1, exr` syntax is unusual and worth checking against assembler grammar if failures appear.
- Study notes: a good map of H8 control-register accessibility by CPU generation and by addressing mode.

## `sources/binutils-gdb/sim/testsuite/h8300/subb.s`
- Purpose: partial `sub.b` coverage for register-register and H8SX memory-destination forms with immediate and register byte sources.
- Important symbols/configuration: `pre_byte`, `byte_dest`, `post_byte` are used to observe post-inc/post-dec pointer effects. An `if (0)` block documents that immediate-to-reg8 form is illegal. Commented opcode words annotate intended encodings.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); tests both arithmetic result and address register side effects for auto-indexing modes.
- Risks: many result comments/checks appear inconsistent with arithmetic expectations because the file mutates `byte_dest` across cases and does not always restore it; this makes section independence weak. CCR coverage is incomplete in register-only cases (`fixme set ccr`).
- Study notes: useful mostly as an addressing-mode/encoding reference; less reliable as a standalone semantic oracle than `subx.s` or shift suites.

## `sources/binutils-gdb/sim/testsuite/h8300/subl.s`
- Purpose: covers `sub.l` immediate and register forms for 32-bit-capable H8 targets, with H8SX-only short immediates.
- Important symbols/configuration: H8SX-only `sub_l_imm3` and `sub_l_imm16`; common `sub_l_imm32` and `sub.l.reg`. Labels emphasize operand-width encoding differences rather than addressing modes.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); exercises assembler immediate syntax variants (`#7:3`, `#0x1111:16`, full 32-bit immediates).
- Risks: CCR verification is explicitly missing throughout, so flag semantics are untested. The label `sub.l.reg` is stylistically unusual but valid for gas local symbol naming.
- Study notes: concise file for ISA-availability boundaries: plain `h8300` excluded, H8SX extends immediate encodings beyond older cores.

## `sources/binutils-gdb/sim/testsuite/h8300/subs.s`
- Purpose: validates the special `subs` instruction, which subtracts small fixed constants from 32-bit registers without affecting condition codes.
- Important symbols/configuration: only forms `#1`, `#2`, `#4` are tested, matching the documented encoding comments. Entire file is gated by `sim_cpu` because `h8300` lacks 32-bit registers.
- Dependencies/integration: built on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); specifically checks the “flags unchanged” contract via `test_cc_clear`.
- Risks: narrow scope by design; no negative/borrow edge cases beyond the fixed `0xa5a5a5a5` seed.
- Study notes: good example of a compact semantic regression focused on a single architectural invariant rather than exhaustive operand modes.

## `sources/binutils-gdb/sim/testsuite/h8300/subw.s`
- Purpose: verifies `sub.w` immediate/register forms across supported H8 generations, with H8SX-only 3-bit immediates.
- Important symbols/configuration: `sub_w_imm3` gated to `h8sx`; `sub_w_imm16` gated to nonzero `sim_cpu`; `sub.w.reg` is universal. Results are checked both in `r0` and, when available, in enclosing `er0`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc). Serves as a smaller-width companion to `subl.s`.
- Risks: CCR behavior is again left as `fixme`, so this only validates data path, not flags.
- Study notes: useful for seeing how 16-bit register operations map into 32-bit extended register views on H8H/S/SX.

## `sources/binutils-gdb/sim/testsuite/h8300/subx.s`
- Purpose: extensive `subx` regression across byte/word/long widths, immediate/register/memory source-destination combinations, and carry-in behavior.
- Important symbols/configuration: fixtures `byte_src/dest`, `word_src/dest`, `long_src/dest`; paired tests `_0`/`_1` distinguish carry clear vs set. H8SX-only blocks cover memory addressing modes and wider forms.
- Dependencies/integration: relies on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc) for carry setup and flag checks; strong integration test for both ALU-with-carry semantics and complex memory operand encodings.
- Risks: some comments say “sum” where subtraction is meant, indicating copy/paste drift. A few operand names/comments (`rs8` on word/long cases) are stale.
- Study notes: this file is a better semantic reference for subtract-with-borrow than `subb.s`, especially because it explicitly checks carry-in effects.

## `sources/binutils-gdb/sim/testsuite/h8300/tas.s`
- Purpose: tests `tas` (test-and-set) behavior on H8S/H8SX, verifying zero/negative flags and that the destination byte’s MSB becomes set.
- Important symbols/configuration: single fixture `byte_dst`; two entry points `tas_ind` and `tas_h8sx`, the latter proving H8SX accepts a different general register in the address operand.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); integrates memory read-modify-write semantics with CCR effects.
- Risks: narrow fixture coverage only checks zero-to-0x80 transition and second-touch negative behavior; it does not test arbitrary preloaded values.
- Study notes: concise demonstration that `tas` is both a flag-setting test and an in-memory atomic-style set of bit 7.

## `sources/binutils-gdb/sim/testsuite/h8300/testutils.inc`
- Purpose: shared macro layer for H8 tests, providing machine selection, start/pass/fail harness glue, register/CCR setup, assertions, and a simple `_write_and_exit` shim.
- Important symbols/configuration: `start` defines `h8300/h8300h/h8300s/h8sx` numeric constants, selects `.h8300*` mode, emits `_start`, message strings, `_write_and_exit`, `_exit`, and `_main`. Assertion macros include `test_h_gr{8,16,32}`, `test_gr_a5a5`, `test_ccr`, and per-flag helpers.
- Dependencies/integration: every H8 assembly testcase includes this. It assumes a simulator/libgloss-like environment with `jsr @@0xc7` for write and `sleep` in `_exit`.
- Risks: `test_ccr` looks inverted: it branches to failure on `bne` but falls through to restore only on equality miss, so this macro may be buggy. `_write_and_exit` contains conditional code guarded by `#if __INT_MAX__ == 32767`, mixing preprocessor-looking syntax into asm comments.
- Study notes: this file is the main ABI/harness contract for the H8 subset; understanding its clobbers and exact flag-test macros is prerequisite for reading the H8 tests correctly.

## `sources/binutils-gdb/sim/testsuite/h8300/xorb.s`
- Purpose: tests `xor.b` on register and H8SX memory destinations plus `xorc` on `ccr` and `exr`.
- Important symbols/configuration: `pre_byte`, `byte_dest`, `post_byte` observe auto-index addressing; `xorc_imm8_ccr` and `xorc_imm8_exr` validate bit toggling in control registers.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); mixes ordinary ALU tests with control-register instruction coverage.
- Risks: several memory-result expectations look inconsistent across sequential tests because `byte_dest` is not always restored; comments sometimes say “or” instead of “xor”. Register-only CCR checks are omitted.
- Study notes: the `xorc` sections are the most robust part: they explicitly toggle each exposed control bit and re-read via `stc`.

## `sources/binutils-gdb/sim/testsuite/h8300/xorl.s`
- Purpose: covers 32-bit XOR immediate/register forms for H8H/S/SX, with H8SX-only 16-bit immediate encoding.
- Important symbols/configuration: `xor_l_imm16` is H8SX-only; `xor_l_imm32` and `xor_l_reg` are common to 32-bit-capable targets.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); mainly assembler syntax and datapath verification.
- Risks: flag semantics are not asserted. The comment says `|` once where XOR is intended.
- Study notes: compact width-specific companion to `xorb.s`/`xorw.s`; useful for immediate-encoding availability, not for addressing-mode coverage.

## `sources/binutils-gdb/sim/testsuite/h8300/xorw.s`
- Purpose: verifies 16-bit XOR immediate and register forms on non-`h8300` H8 variants.
- Important symbols/configuration: `xor_w_imm16` is gated by `sim_cpu`; `xor_w_reg` is common. Checks both word register and enclosing extended register views.
- Dependencies/integration: relies on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc).
- Risks: like other simple arithmetic suites here, CCR behavior is not tested.
- Study notes: useful as a minimal example of how the tests expect upper halves of `erN` to remain unchanged when only `rN` is written.

## `sources/binutils-gdb/sim/testsuite/iq2000/pass.s`
- Purpose: smoke test ensuring the IQ2000 simulator can start and execute the simplest pass path.
- Important symbols/configuration: only `start` and `pass` macros are used; `# mach: iq2000` ties selection to the target simulator.
- Dependencies/integration: entirely depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/iq2000/testutils.inc) for startup and syscall-based I/O/exit.
- Risks: no architectural instruction coverage beyond simulator bootstrap/syscall path.
- Study notes: representative pattern for “sim doesn’t die immediately” tests across architectures.

## `sources/binutils-gdb/sim/testsuite/iq2000/testutils.inc`
- Purpose: IQ2000 test harness macros for startup, write-based `pass`/`fail`, and `exit`.
- Important symbols/configuration: uses `syscall` with trap function IDs in `r4`; `pass`/`fail` construct string addresses via `%hi/%lo`; `start` only emits `_start`.
- Dependencies/integration: included by IQ2000 tests; encodes the simulator’s syscall ABI assumptions directly in assembly.
- Risks: macros place message strings in `.data` inside expansion sites, which is fine for tiny tests but can surprise layout-sensitive code.
- Study notes: demonstrates architecture-specific harness minimalism compared with the richer H8 macro layer.

## `sources/binutils-gdb/sim/testsuite/lib/compilercheck.c`
- Purpose: build-system probe to confirm a working C compiler/preprocessor exists for the target toolchain.
- Important symbols/configuration: single `main` returning `0`; no headers or target dependencies.
- Dependencies/integration: likely compiled by DejaGnu or configure-side logic rather than executed for instruction semantics.
- Risks: only tests compile/link basics, not runtime environment.
- Study notes: this is harness infrastructure, not simulator instruction coverage.

## `sources/binutils-gdb/sim/testsuite/lib/linuxcheck.c`
- Purpose: compile-time probe for Linux-targeting toolchains.
- Important symbols/configuration: gated on `__linux__`; emits `#error "not linux"` otherwise.
- Dependencies/integration: used by the test harness to choose Linux-specific expectations or skip unsupported tests.
- Risks: depends on compiler predefined macros rather than runtime ABI reality.
- Study notes: purely target-environment detection.

## `sources/binutils-gdb/sim/testsuite/lib/newlibcheck.c`
- Purpose: compile-time probe for newlib-based toolchains.
- Important symbols/configuration: includes `<newlib.h>` and accepts either `__NEWLIB__` or `_NEWLIB_VERSION`.
- Dependencies/integration: harness-side feature detection for tests that assume newlib/libgloss support.
- Risks: compile failure if `<newlib.h>` is absent, by design.
- Study notes: distinguishes library stack, not simulator behavior.

## `sources/binutils-gdb/sim/testsuite/lm32/pass.s`
- Purpose: LM32 simulator smoke test.
- Important symbols/configuration: only `start` and `pass`.
- Dependencies/integration: delegates startup and syscall conventions to [`testutils.inc`](sources/binutils-gdb/sim/testsuite/lm32/testutils.inc).
- Risks: only validates base harness viability.
- Study notes: mirrors IQ2000/MicroBlaze smoke-test structure.

## `sources/binutils-gdb/sim/testsuite/lm32/testutils.inc`
- Purpose: LM32 startup and syscall helper macros for pass/fail/exit.
- Important symbols/configuration: `scall` trap ABI with function code in `r8`; `start` also emits a `_fstack` data block, suggesting simulator/program startup expects a stack object.
- Dependencies/integration: included by LM32 tests; message-address construction uses `mvhi`/`ori` with `hi()/lo()`.
- Risks: `_fstack` is always emitted by `start`, so tests implicitly depend on this layout contract.
- Study notes: stack fixture emission makes this harness slightly less trivial than the IQ2000 version.

## `sources/binutils-gdb/sim/testsuite/local.mk`
- Purpose: Automake fragment driving simulator testsuite execution, `site-sim-config.exp` generation, and DejaGnu parallel/single-job behavior.
- Important symbols/configuration: `EXTRA_DEJAGNU_SITE_CONFIG`, `DO_RUNTEST`, pattern rules for `check/%.exp`, `check-DEJAGNU-{parallel,single}`, and cleanup of `testrun.{sum,log}`. `site-sim-config.exp` captures `SIM_PRIMARY_TARGET`, dirs, and `SIM_TOOLCHAIN_VARS`.
- Dependencies/integration: integrates automake, `runtest`, Expect, per-test `.exp` files, and `dg-extract-results.sh`. Included via `include %D%/common/local.mk`.
- Risks: parallel mode shells out through `find`/`sed`/backticks, so portability depends on GNU userland (`find -printf`). Rule patterns intentionally ignore config/lib `.exp` directories.
- Study notes: key file for understanding how the tests are discovered and how out-of-tree object/result directories are structured.

## `sources/binutils-gdb/sim/testsuite/m32c/blinky.s`
- Purpose: sample endless-loop M32C program to blink simulator LEDs by writing to a device-mapped address.
- Important symbols/configuration: `_start`, `top`, and `loop`; writes `r0h` to `[a0]` at address `0xe1`, with a delay loop in `r1`.
- Dependencies/integration: standalone sample, not a pass/fail harness-driven testcase.
- Risks: infinite loop by design; meaningful only if simulator models the LED MMIO side effect.
- Study notes: useful as a simple device-output demo rather than a regression.

## `sources/binutils-gdb/sim/testsuite/m32c/fail.s`
- Purpose: negative smoke test expecting failure output/behavior on M32C.
- Important symbols/configuration: annotated with `# xerror:` and linker script override `-T.../sample.ld`.
- Dependencies/integration: includes [`testutils.inc`](sources/binutils-gdb/sim/testsuite/m32c/testutils.inc) and uses its `fail` macro.
- Risks: outcome depends on harness interpreting `xerror` correctly.
- Study notes: shows testsuite can validate expected failures, not only passes.

## `sources/binutils-gdb/sim/testsuite/m32c/gloss.s`
- Purpose: tiny support routines for the `sample2.x` test, providing simulator-observable `_exit` and `_foo`.
- Important symbols/configuration: both functions write a byte (`1` or `2`) to `0xe0000` and return via `rts`.
- Dependencies/integration: paired with [`sample2.c`](sources/binutils-gdb/sim/testsuite/m32c/sample2.c); comments say this is used by the `sample2.x` build target.
- Risks: no calling-convention checks here; behavior is only visible if simulator models the MMIO address.
- Study notes: this is effectively a linker-side companion stub, not a standalone test.

## `sources/binutils-gdb/sim/testsuite/m32c/pass.s`
- Purpose: M32C smoke test using the standard pass harness.
- Important symbols/configuration: linker script override `sample.ld`; calls `start` then `pass`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/m32c/testutils.inc).
- Risks: mostly harness validation.
- Study notes: same role as pass tests on other architectures.

## `sources/binutils-gdb/sim/testsuite/m32c/sample.s`
- Purpose: minimal M32C instruction sample executing a couple of arithmetic shifts and then `brk`.
- Important symbols/configuration: loads `0x1234` into `r1`, copies to `r3`, then pipelines `sha.w #-8` and `sha.w #-7` on the same line before `brk`.
- Dependencies/integration: standalone sample, likely intended for debugger/simulator stepping rather than pass/fail automation.
- Risks: no assertions; only useful if external harness inspects the stopped state.
- Study notes: demonstrates M32C multi-operation line syntax and `brk` termination.

## `sources/binutils-gdb/sim/testsuite/m32c/sample2.c`
- Purpose: simple C entrypoint for the `sample2.x` target, driving calls into simulator-visible support functions.
- Important symbols/configuration: declares `exit(int)` and calls `foo(1,2,3,4)` then `exit(5)` from `start()`.
- Dependencies/integration: expects external `foo`/`exit` definitions, supplied in part by [`gloss.s`](sources/binutils-gdb/sim/testsuite/m32c/gloss.s). Useful for testing C-to-assembly linkage/calling convention.
- Risks: `foo` is undeclared in C, relying on old-style implicit declaration behavior or permissive compiler settings.
- Study notes: exposes ABI/call marshalling more than simulator instruction semantics.

## `sources/binutils-gdb/sim/testsuite/m32c/testutils.inc`
- Purpose: M32C pass/fail/exit/start macros using simulator trap I/O.
- Important symbols/configuration: writes trap function code to `0x400`; `pass`/`fail` push byte count on stack and then apply `add.w #-3, sp`, with a comment noting simulator-specific offset expectations.
- Dependencies/integration: shared by M32C tests; assumes a particular sim trap ABI and stack layout quirk.
- Risks: the `-3` stack adjustment is explicitly suspicious and simulator-specific; any ABI change could break all harness output.
- Study notes: good example of a harness encoding nonstandard simulator calling conventions directly into macros.

## `sources/binutils-gdb/sim/testsuite/m32r/testutils.inc`
- Purpose: M32R shared harness plus utility macros for registers, condition bits, and accumulator testing.
- Important symbols/configuration: `start/pass/fail/exit`, `mvi_h_gr`, `mvaddr_h_gr`, `test_h_gr`, condition-bit helpers, and accumulator helpers `mvi_h_accum0` / `test_h_accum0`.
- Dependencies/integration: used by M32R tests not shown here; trap ABI uses `trap #0`.
- Risks: comments note `r0-r3` are clobbered by macros, so tests must respect that calling convention.
- Study notes: richer than most testutils files because it abstracts architectural accumulator and condition-bit features.

## `sources/binutils-gdb/sim/testsuite/m68hc11/pass.s`
- Purpose: M68HC11 smoke test.
- Important symbols/configuration: simply `start` then `pass`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/m68hc11/testutils.inc).
- Risks: no ISA coverage beyond debug trap/output path.
- Study notes: straightforward sanity target.

## `sources/binutils-gdb/sim/testsuite/m68hc11/testutils.inc`
- Purpose: M68HC11 harness macros using special debug instruction bytes for write/exit.
- Important symbols/configuration: `exit` emits raw bytes `0xcd 0x03`; `pass` uses fixed text addresses (`0x8000` for `_pass`, `0x8006` for `_fail`) because the simulator loads all sections at `.text` base.
- Dependencies/integration: all M68HC11 tests depend on its fixed layout assumptions.
- Risks: address stability is hard-coded; comments explicitly say non-text section addresses are ignored by the simulator, so layout-sensitive.
- Study notes: unusual among harnesses because it relies on exact section placement rather than relocatable symbol references.

## `sources/binutils-gdb/sim/testsuite/mcore/fail.s`
- Purpose: MCore negative smoke test expecting failure.
- Important symbols/configuration: marked `# xerror:`; invokes `fail`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: depends on harness expected-error semantics.
- Study notes: mirror of M32C/MicroBlaze fail-smoke style.

## `sources/binutils-gdb/sim/testsuite/mcore/lsr.s`
- Purpose: validates register-count logical shift right on MCore.
- Important symbols/configuration: constructs `-1` with `bmaski r2,32`, shift count `24` in `r3`, compares result to an 8-bit mask in `r1`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: single case only; no edge counts.
- Study notes: concise targeted instruction regression.

## `sources/binutils-gdb/sim/testsuite/mcore/lsri.s`
- Purpose: validates immediate-count logical shift right on MCore.
- Important symbols/configuration: same setup as `lsr.s` but uses `lsri r2,24`.
- Dependencies/integration: same harness as other MCore tests.
- Risks: only one immediate case.
- Study notes: useful pair with `lsr.s` to distinguish register vs immediate decoder paths.

## `sources/binutils-gdb/sim/testsuite/mcore/pass.s`
- Purpose: MCore smoke test.
- Important symbols/configuration: `start` then `pass`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: harness-only coverage.
- Study notes: baseline simulator liveness check.

## `sources/binutils-gdb/sim/testsuite/mcore/rotli.s`
- Purpose: checks rotate-left-immediate semantics on MCore.
- Important symbols/configuration: starts from all-ones, clears bits 0 and 1, rotates by 16, compares against a recomputed `0xfffcffff`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: only one rotate count/pattern.
- Study notes: simple but good for distinguishing rotate from shift semantics.

## `sources/binutils-gdb/sim/testsuite/mcore/sextb.s`
- Purpose: verifies sign-extension from byte on MCore.
- Important symbols/configuration: synthesizes `-120` two ways: via `bgeni`/`addi`/`sextb` and via `movi`/`not`, then compares.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: single representative negative input.
- Study notes: idiomatic demonstration of deriving expected values without hard-coding a literal negative immediate.

## `sources/binutils-gdb/sim/testsuite/mcore/sexth.s`
- Purpose: verifies sign-extension from halfword on MCore.
- Important symbols/configuration: builds `-32760` via `bgeni`/`addi`/`sexth` and via `bmaski`/`subi`/`not`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: comments mention `sext.b/sext.h` generically but only `sexth` is exercised here.
- Study notes: another compact equivalence-style test.

## `sources/binutils-gdb/sim/testsuite/mcore/testutils.inc`
- Purpose: MCore harness macros for pass/fail/exit/start.
- Important symbols/configuration: `pass`/`fail` use `trap 1` with function ID in `r1`, stdout in `r2`, string in `r3`, count in `r4`; `exit` emits raw bytes `0x00 0x50`.
- Dependencies/integration: common to MCore tests.
- Risks: mixes macro-generated `.data` into expansion sites like many other harnesses; raw-byte exit encoding is simulator-contract sensitive.
- Study notes: small, conventional harness aside from byte-encoded exit.

## `sources/binutils-gdb/sim/testsuite/microblaze/fail.s`
- Purpose: MicroBlaze negative smoke test with explicit expected status/output.
- Important symbols/configuration: metadata asserts `status: 1` and `output: fail\n`.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc).
- Risks: minimal coverage, but useful to validate harness status/output matching.
- Study notes: better specified than many `xerror` tests because it declares both exit status and text.

## `sources/binutils-gdb/sim/testsuite/microblaze/pass.s`
- Purpose: MicroBlaze smoke test.
- Important symbols/configuration: `start` then `pass`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc).
- Risks: harness-only.
- Study notes: baseline simulator startup verification.

## `sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc`
- Purpose: MicroBlaze system-call and pass/fail/start macros.
- Important symbols/configuration: `system_call` uses `brki r14, 8`; `write` macro passes args in `r5-r7`; `exit` uses `addi r3` then `bri 0`.
- Dependencies/integration: included by MicroBlaze tests; assumes libgloss/Linux-like syscall numbering.
- Risks: `exit` bypasses `system_call`, so it depends on simulator-specific “branch to zero terminates” behavior rather than OS ABI.
- Study notes: distinct from the others because it exposes a reusable `write` macro.

## `sources/binutils-gdb/sim/testsuite/mips/fpu64-ps-sb1.s`
- Purpose: SB-1-specific paired-single floating-point regression for `div.ps`, `recip.ps`, `rsqrt.ps`, and `sqrt.ps`.
- Important symbols/configuration: local macro `check_ps` extracts upper/lower singles with `cvt.s.pu/pl` and compares against expected constants; sets CP0 Status bits `FR`, `CU1`, and `SBX`.
- Dependencies/integration: uses MIPS [`testutils.inc`] and simulator `setup`/`writemsg` helpers from included files not shown here. Integrates CP0 state, FPU paired-single ops, and pass/fail harness.
- Risks: assumes exact floating-point results for tested constants; if the simulator models approximation differently for reciprocal/rsqrt, this will fail hard.
- Study notes: narrow SB-1 extension coverage layered on top of general paired-single infrastructure.

## `sources/binutils-gdb/sim/testsuite/mips/fpu64-ps.s`
- Purpose: broad paired-single (`ps`) MIPS FPU regression covering loads/stores, pack/unpack, arithmetic, moves conditioned on GPR/FCC state, alignment operations, and basic comparisons.
- Important symbols/configuration: `check_ps` macro is the core assertion helper; test data is embedded with `.dword`; CP0 Status `FR` and `CU1` are enabled manually. Many local `writemsg` checkpoints isolate failures.
- Dependencies/integration: depends on included MIPS harness/utilities not shown (`testutils.inc`, `setup`, `writemsg`). Exercises simulator handling of FPU register layout, FCC bits, endianness-sensitive `alnv.ps`, and COP1 control transfers.
- Risks: dense file with many stateful sections; failures can come from CP0 setup, endianness handling, or FPU compare/move semantics. It only lightly tests `c.cond.ps`, as noted in comments.
- Study notes: strongest reference in this subset for MIPS paired-single semantics and for how the testsuite structures multi-step floating-point diagnostics.

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-1.s`
- Purpose: verifies the simulator reports MFHI/MFLO hazard violations on older MIPS-family machines where HI/LO reuse is too close.
- Important symbols/configuration: `# output:` expects a hazard diagnostic and stopped-program message; `hilo` macro comes from `hilo-hazard.inc`.
- Dependencies/integration: depends on unseen `hilo-hazard.inc` and MIPS `testutils.inc`; machine list is the main configuration here.
- Risks: without the included macro body, exact instruction sequence is opaque from this prompt.
- Study notes: this is simulator-diagnostic testing, not just architectural result testing.

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-2.s`
- Purpose: same hazard sequence as `hilo-hazard-1.s`, but for CPUs that should *not* fault on it.
- Important symbols/configuration: machine list limited to `vr5500 mips32 mips64`; expected output is plain `pass`.
- Dependencies/integration: same unseen include dependencies as the other HILO hazard tests.
- Risks: semantics are entirely in the shared include.
- Study notes: pair this with `-1` to understand how the testsuite partitions hazard behavior by ISA generation.

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-3.s`
- Purpose: tests that inserting two nops between HI/LO-sensitive operations avoids hazards on r6/all architectures.
- Important symbols/configuration: target metadata uses `-mips32r6 -mips64r6 all`; expected output is `pass`.
- Dependencies/integration: same shared `hilo-hazard.inc` sequence with different assembler/architecture context.
- Risks: again opaque without the include body.
- Study notes: this file is about timing/hazard model, not arithmetic correctness.

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-4.s`
- Purpose: microMIPS version of the HI/LO hazard-spacing test, expecting success.
- Important symbols/configuration: assembles with `-mmicromips`; includes local copyright block because it is a contributed specialized testcase.
- Dependencies/integration: shares the same `hilo` macro and harness pattern as the other hazard files.
- Risks: microMIPS encoding differences make this a distinct decoder-path test even if semantics match `-3`.
- Study notes: useful to remember that hazard behavior is tested across ISA encodings, not only classic MIPS mode.

## `sources/binutils-gdb/sim/testsuite/mips/mdmx-ob-sb1.s`
- Purpose: SB-1-specific MDMX `.ob` regression, mostly for `pavg`, `pabsdiff`, and accumulator variant `pabsdiffc`.
- Important symbols/configuration: uses helpers from `utils-mdmx.inc` like `ld_ob`, `ck_ob`, `ld_acc_ob`, `ck_acc_ob`; explicitly sets CP0 `Status.SBX`.
- Dependencies/integration: depends on MIPS harness plus unseen MDMX utility include. Combines SIMD vector and accumulator behavior with SB-1 extension enablement.
- Risks: exact packed-byte expectations are hard-coded; any endian/packing discrepancy will cascade. Coverage is narrower than the generic `mdmx-ob.s`.
- Study notes: good focused reference for SB-1-only opcode subset layered over MDMX machinery.

## `sources/binutils-gdb/sim/testsuite/mips/mdmx-ob.s`
- Purpose: large generic MDMX `.ob` packed-byte regression covering non-accumulator ops, accumulator ops, rounding/scaling, condition-code comparisons, and conditional picks.
- Important symbols/configuration: uses many macros from `utils-mdmx.inc`: vector loaders/checkers, accumulator checkers, and FCC helpers. Sections are organized by operation families and operand styles (`v`, `ev`, `cv`).
- Dependencies/integration: depends on MIPS harness and MDMX utility include; exercises FPU/vector state, accumulator state, FCC bits, and constant/element addressing semantics.
- Risks: this is dense and stateful; failures may come from packing, signed-vs-unsigned interpretation, accumulator lane layout, or FCC handling. Many checks assume exact saturation/rounding rules.
- Study notes: best file here for understanding how binutils-gdb sim tests complex SIMD-style extensions: lots of explicit golden vectors, helper macros, and per-op `writemsg` checkpoints.
