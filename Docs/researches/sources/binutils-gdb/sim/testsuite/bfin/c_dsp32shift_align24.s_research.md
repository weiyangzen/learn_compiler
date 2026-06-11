# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_align24.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_align24.s`
Purpose: Companion test for `ALIGN24`, checking 24-bit alignment/splice semantics. Important symbols: `ALIGN24` across the same patterned register sets used by `ALIGN16` and `ALIGN8`, letting the suite compare width-specific behavior. Dependencies/integration: another ISA-level regression for the BFIN simulator’s barrel-shift/alignment datapath. Risks/study notes: because outputs mix bytes from both operands, this file is mainly useful as an expected-value corpus for emulator authors.
