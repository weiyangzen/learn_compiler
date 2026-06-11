# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noavx512-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noavx512-1.s`
Purpose: feature-toggle test for `.noavx512*` directives across many AVX-512 subsets. Important symbols/config: `.irp isa, default, .noavx512bw, ...`, representative instructions for BW/CD/DQ/ER/F/IFMA/PF/VBMI; integration role: validates that subset-specific disable directives reject only the intended instruction families; risks/study notes: the post-loop plain AVX/SSE instructions provide control cases that should remain valid.
