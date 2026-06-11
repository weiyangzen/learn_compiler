# Research: sources/bpf-next/include/linux/mtd/gen_probe.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/gen_probe.h`
- Purpose: generic chip-probing interface for map-based flash detection.
- Key symbols: `struct chip_probe` with `probe_chip()` callback, `mtd_do_chip_probe()` entry point.
- Dependencies/integration: ties together `flashchip.h`, `map.h`, and CFI metadata; probe implementations fill chip maps and CFI private state before an MTD device is instantiated. Risk/study notes: callback signature exposes low-level base offsets and chip maps directly, so probe code must align with map bus-width semantics.
