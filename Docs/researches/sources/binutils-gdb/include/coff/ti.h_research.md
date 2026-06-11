# Research: sources/binutils-gdb/include/coff/ti.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/ti.h`
- Purpose and integration: generic TI COFF framework, intended to be customized by target headers before inclusion. It defines TI file headers, COFF0/1/2 versioning, section-header version differences, alignment/page hooks, TI symbol adjustments, and TI relocation formats.
- Important symbols and risks: required predefines `TI_TARGET_ID`, `TICOFF_TARGET_ARCH`, `OCTETS_PER_BYTE_POWER`; version macros `COFF0_P`/`COFF2_P`; `COFF_ADJUST_*` hooks; section-size/page macros; and TI relocations like `R_PARTLS16`. This header is macro-driven and fragile: wrong target predefines or wrong COFF version assumptions produce structurally incorrect parsing/writing.
