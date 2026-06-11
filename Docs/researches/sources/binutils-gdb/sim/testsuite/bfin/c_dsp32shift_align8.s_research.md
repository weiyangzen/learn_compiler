# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_align8.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_align8.s`
Purpose: Tests `ALIGN8`, the 8-bit alignment form. Important symbols: `ALIGN8` plus carefully chosen inputs where each byte is identifiable; expected outputs expose byte-lane insertion and rotation rules. Dependencies/integration: complements `ALIGN16`/`ALIGN24` so the shift-alignment family is covered at all granularities visible here. Risks/study notes: some later chained cases effectively self-feed aligned values, so a decoding bug early in a block would poison the rest of that block’s expectations.
