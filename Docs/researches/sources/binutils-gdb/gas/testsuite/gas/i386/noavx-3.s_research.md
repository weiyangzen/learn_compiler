# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noavx-3.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noavx-3.s`
Purpose: richer `.arch [.avxX|.noavxX]` feature-toggle matrix spanning AVX, AVX2, F16C, FMA, FMA4, XOP, and fallback SSE/MMX instructions. Important symbols/config: multiple `.arch` transitions, instructions representative of each extension family; integration role: checks dependency layering between AVX base and dependent subextensions; risks/study notes: the file’s sequencing shows which instructions should survive `.noavx2` versus full `.noavx`.
