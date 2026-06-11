# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nommx-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nommx-1.s`
Purpose: source-driven `.arch .nommx` and related extension toggle test. Important symbols/config: `.arch .mmx`, `.3dnow`, `.3dnowa`, `.nommx`, instructions `emms`, `movd`, `femms`, `pswapd`; integration role: validates MMX-family feature gating and derived extension dependencies; risks/study notes: 3DNow lines show that “MMX off” impacts more than plain `emms`.
