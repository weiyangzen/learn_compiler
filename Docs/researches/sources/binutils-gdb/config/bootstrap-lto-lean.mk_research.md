# Research: sources/binutils-gdb/config/bootstrap-lto-lean.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-lto-lean.mk`
Purpose: enable slimmer LTO mainly in stage3 and profile-guided bootstrap generator stages.

Important symbols/configuration: `-flto=jobserver` on selected stages, overrides `STAGEtrain_CFLAGS`, sets `LTO_{AR,RANLIB,NM}`, exports tool overrides, `do-compare=/bin/true`. Dependencies: linker plugin-capable host, prev-stage `gcc-ar/gcc-ranlib/gcc-nm`, GNU make jobserver. Integration role: bootstrap LTO mode that avoids normal compare. Risks/study notes: assumes plugin-capable host linker; compare is disabled entirely.
