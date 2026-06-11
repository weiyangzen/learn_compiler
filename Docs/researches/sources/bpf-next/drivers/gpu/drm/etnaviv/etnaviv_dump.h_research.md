# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.h

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.h`
- Purpose: dump file format definitions for etnaviv devcoredumps.
- Important symbols/configuration: enum tags `ETDUMP_BUF_*`, magic `ETDUMP_MAGIC`, `struct etnaviv_dump_object_header`, and `struct etnaviv_dump_registers`.
- Dependencies: consumed by dump producer code; potentially by offline parsers, though none are shown here.
- Integration role: on-disk/in-memory schema for etnaviv crash dumps.
- Risks: format evolution must preserve parser expectations; headers encode little-endian fields explicitly.
- Study notes: `data[2]` in the header is generic per-object auxiliary storage, used in `etnaviv_dump.c` for BOMAP offsets.
