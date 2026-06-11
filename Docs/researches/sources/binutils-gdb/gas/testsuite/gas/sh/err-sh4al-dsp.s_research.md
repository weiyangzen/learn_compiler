# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4al-dsp.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4al-dsp.s`
Purpose: negative test for SH4AL-DSP-only operand restrictions and dual-issue pairing rules. Important symbols/config: assembled with `-dsp`; checks invalid `ldrc` operand, `movx/movy` lane/register constraints, mandatory `nopx`/`nopy`, duplicate `movx/movy`, and invalid `dct`/`pmuls` combinations. Dependencies/integration: stresses the SH DSP packetizer/parser rather than simple opcode decoding. Risks/study notes: this file encodes semantic constraints that are not obvious from mnemonic syntax alone.
