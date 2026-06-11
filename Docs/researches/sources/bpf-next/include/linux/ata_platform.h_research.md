# Research: sources/bpf-next/include/linux/ata_platform.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/ata_platform.h`
- Purpose: platform-driver glue declarations for PATA/SATA devices not using standard PCI discovery.
- Important symbols: `struct pata_platform_info` with `ioport_shift`, `__pata_platform_probe()` helper, and `struct mv_sata_platform_data`.
- Dependencies/integration: used by platform ATA drivers and board files; probe helper expects resources, PIO mask, host template, and 16-bit mode flag.
- Risks/study notes: `ioport_shift` is the notable hardware-quirk knob; wrong spacing breaks register access across the whole host.
