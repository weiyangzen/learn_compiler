# Research: sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.h

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.h`
Small shared header for the ptdump subsystem. It defines `flag_info`, `ptdump_pg_level`, declares `pg_level[5]`, and exposes `pt_dump_size()`.

Its integration role is to decouple architecture-specific flag tables from the common dump engine.
