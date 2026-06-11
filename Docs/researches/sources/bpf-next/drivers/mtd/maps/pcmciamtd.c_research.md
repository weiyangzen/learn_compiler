# Research: sources/bpf-next/drivers/mtd/maps/pcmciamtd.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/pcmciamtd.c`
- PCMCIA flash/ROM/RAM map driver with two access modes: direct window access and remapped-window access for large cards. Important symbols are `struct pcmciamtd_dev`, `remap_window()`, CIS tuple parsers, module parameters (`bankwidth`, `force_size`, `setvpp`, `mem_type`, etc.), and the `pcmcia_driver` hooks.
- It depends on the PCMCIA core, `map_info`, and MTD chip probes (`jedec_probe`, `cfi_probe`, `map_ram`, `map_rom`). Study notes: this is a good example of mapping-layer virtualization over a banked aperture; visible risks are minimal but include swapped suspend/resume debug messages and very parameter-driven behavior that can override CIS-derived geometry.
