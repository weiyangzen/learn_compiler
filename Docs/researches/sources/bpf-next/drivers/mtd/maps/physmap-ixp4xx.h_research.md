# Research: sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.h

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.h`
- Thin config wrapper for `of_flash_probe_ixp4xx()`, with a no-op stub when the feature is disabled.
- Integration is straightforward header-only plumbing for `physmap-core.c`.
