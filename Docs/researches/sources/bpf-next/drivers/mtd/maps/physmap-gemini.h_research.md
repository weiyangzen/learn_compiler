# Research: sources/bpf-next/drivers/mtd/maps/physmap-gemini.h

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-gemini.h`
- Small config wrapper exposing `of_flash_probe_gemini()` when `CONFIG_MTD_PHYSMAP_GEMINI` is enabled and a stub otherwise.
- Integration role is purely compile-time decoupling between `physmap-core.c` and the Gemini helper implementation.
