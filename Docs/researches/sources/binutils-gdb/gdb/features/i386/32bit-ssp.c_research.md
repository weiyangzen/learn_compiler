# Research: sources/binutils-gdb/gdb/features/i386/32bit-ssp.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-ssp.c`
Purpose: generated builder for 32-bit x86 user shadow stack pointer exposure. Important symbols/config: single `pl3_ssp` register typed as `data_ptr`. Dependencies/integration: optional CET-related extension to the i386 register file. Risks/study: tiny feature; naming ties it to privilege level 3 shadow stack state.
