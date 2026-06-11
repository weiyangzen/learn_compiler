# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noavx-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noavx-1.s`
Purpose: source-driven `.arch .noavx` gate test around `vzeroupper`. Important symbols/config: `.arch generic32`, `.arch .avx`, `.arch .noavx`; integration role: verifies AVX feature enable/disable transitions; risks/study notes: single mnemonic isolates gating cleanly.
