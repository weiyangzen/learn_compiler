# Research: sources/bpf-next/drivers/mtd/maps/netsc520.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/netsc520.c`
- Fixed map driver for the AMD NetSc520 demo board, with four virtual partitions over a single flash bank. It probes in order `cfi_probe`, `map_ram`, then `map_rom`.
- Dependencies are minimal, but there is a visible configuration inconsistency: comments and partition layout describe a 16 MiB flash, while `WINDOW_SIZE` is only `0x00100000` (1 MiB) and partition offsets extend to `0x00f80000`, so the map size and partition scheme do not match.
