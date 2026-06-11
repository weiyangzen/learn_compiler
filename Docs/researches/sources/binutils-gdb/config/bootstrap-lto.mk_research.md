# Research: sources/binutils-gdb/config/bootstrap-lto.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-lto.mk`
Purpose: standard slim-LTO bootstrap for stage2/stage3 and profile stages.

Important symbols/configuration: stage flags `-flto=jobserver -frandom-seed=1`, `LTO_{AR,RANLIB,NM}`, exports/flags-to-pass, `do-compare=contrib/compare-lto`, `extra-compare=gcc/lto1$(exeext)`. Dependencies: host linker plugin support and prev-stage LTO wrapper tools. Integration role: primary LTO bootstrap profile. Risks/study notes: compare logic differs from normal bootstrap and explicitly compares `lto1`.
