# Research: sources/bpf-next/drivers/mtd/maps/physmap-versatile.h

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-versatile.h`
- Compile-time wrapper for `of_flash_probe_versatile()` with a stubbed no-op form when the config is disabled.
- Its only role is to let `physmap-core.c` call the hook unconditionally.
