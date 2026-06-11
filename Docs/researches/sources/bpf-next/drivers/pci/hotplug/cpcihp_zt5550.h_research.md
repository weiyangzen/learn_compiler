# Research: sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.h

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.h`
- Purpose: register map and constants for the ZT5550 CompactPCI host controller.
- Important symbols: direct register offsets (`CSR_*`), indexed register IDs (`HC_*`, `FAULT_*`, `SERIAL_*`), interrupt mask bits, and the legacy `ENUM_PORT`/`ENUM_MASK`.
- Integration role: hardware definition layer consumed by `cpcihp_zt5550.c`.
- Risks: pure magic-number header; correctness depends entirely on hardware documentation matching these offsets and masks.
- Study notes: useful as the compact hardware ABI reference when reading MMIO accesses in the driver.
