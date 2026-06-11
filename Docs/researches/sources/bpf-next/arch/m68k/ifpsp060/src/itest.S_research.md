# Research: sources/bpf-next/arch/m68k/ifpsp060/src/itest.S

Source group: `group-000758-241b5f131cd8`
Grouped report: `Docs/researches/groups/group-000758-241b5f131cd8_research.md`

## `sources/bpf-next/arch/m68k/ifpsp060/src/itest.S`

This file is a self-contained Motorola 68060 instruction-validation harness for the ISP package. `_060TESTS_` builds a small stack-frame workspace, prints a start banner, then runs grouped subtests for `mulu/muls` 64-bit multiply, `divu/divs` 64-bit divide, `cmp2/chk2`, `movep`, effective-address decoding, `cas`, and `cas2`. Each group resets `TESTCTR`, prints a label, executes numbered cases, and finishes through `chk_test`, which prints either `passed` or the failing test number plus `failed`.

Important symbols are the frame-local offsets (`SREGS`, `IREGS`, `SCCR`, `ICCR`, `TESTCTR`, `EAMEM`, `EASTORE`, `DATA`) and the common helpers `chkregs` and `error`. The test pattern is consistent: seed registers from `DEF_REGS`, set input operands and expected CCR/register snapshots in `IREGS`/`ICCR`, execute the instruction under test, capture actual post-state into `SREGS`/`SCCR`, then compare. `chkregs` compares 15 longwords of register image plus CCR, so the suite is asserting exact architectural side effects, not just result values. `_print_str` and `_print_num` are trampolines that fetch callable targets from a PC-relative table near `TESTTOP`, so output depends on external function pointers being installed there.

Integration-wise, this looks like a low-level conformance test source intended to be linked into a larger 68060 software package test environment. It depends on 68060-specific instruction forms and assembler syntax, including advanced indexed/indirect EA forms (`[...],...`) and special syntax like `%zpc`/`%za4`, so toolchain compatibility is a real constraint. The file also deliberately exercises unaligned and unusual addresses in `movp`, `cas`, `cas2`, and EA tests, which is useful for decoder validation but makes the suite fragile if the assembler, emulator, or CPU core does not exactly match expected 68060 behavior.

Study notes: the easiest way to read it is by the repeated harness idiom rather than individual instructions. `mulul_*`, `divul_*`, `cas*`, and `ea_*` are case tables encoded as labels, with `TESTCTR` acting as the externally reported case number. Several cases are commented out, so visible coverage is intentionally incomplete. The `ea_*` block is the most ABI/tooling-relevant portion: it systematically enumerates addressing modes across address registers, pre/post inc/dec, displacements, scaled indexes, PC-relative forms, and memory-indirect forms, making this file especially valuable for validating an assembler, decoder, or emulation backend.
