# Research: sources/bpf-next/drivers/md/dm-zero.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-zero.c`
- Purpose: minimal device-mapper target that returns zeroes on reads and silently drops writes/discards.
- Important symbols/configuration: `zero_ctr()` accepts no arguments and advertises discard support; `zero_map()` zero-fills read bios, kills readahead reads, ignores writes/discards, and completes bios immediately; `zero_io_hints()` exposes very permissive discard limits.
- Dependencies: only core device-mapper and bio/module infrastructure.
- Integration role: simple utility target registered as `"zero"` with `DM_TARGET_NOWAIT`, useful as a dummy backend.
- Risks: intentionally limited behavior; any bio op other than read/write/discard is killed.
- Study notes: this is a compact reference target for DM table constructor/map/status style with almost no state.
