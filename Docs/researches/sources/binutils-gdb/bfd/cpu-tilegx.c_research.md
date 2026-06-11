# Research: sources/binutils-gdb/bfd/cpu-tilegx.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-tilegx.c`
- Purpose: registers 64-bit TILE-Gx as default and 32-bit TILE-Gx as alternate.
- Important symbols/deps: macro `N(...)` fills `bfd_arch_info_type`; exports `bfd_tilegx_arch` and `bfd_tilegx32_arch`.
- Integration/risk/study: the `next` chain is the only place the 32-bit variant is surfaced here, so machine discovery depends on preserving that link.
