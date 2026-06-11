# Research: sources/bpf-next/tools/power/cpupower/debug/x86_64/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/x86_64/Makefile`
Purpose: x86_64 build wrapper reusing selected i386 debug sources.

Important symbols/configuration: builds only `centrino-decode` and `powernow-k8-decode` from the sibling i386 sources.

Dependencies: standard compiler and the reused source files.

Integration role: provides 64-bit builds of the MSR-decoding tools without duplicating code.

Risks/study notes: excludes BIOS-memory/LRMI tools that are less applicable or harder to support on x86_64.
