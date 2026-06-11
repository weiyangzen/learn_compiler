# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_register.h

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_register.h`
- Purpose: BAR0 fixed-register layout and status/driver bit definitions.
- Important symbols: `struct gve_registers` with device/adminq/MMIO fields; device status flags for reset, link, report-stats, and device-is-reset; driver status flags for run/reset.
- Dependencies: used by probe/setup for reading queue limits and writing driver version, and by service/reset paths for status polling.
- Integration role: low-level ABI bridge between PCI BAR mapping in `gve_main.c` and the rest of the driver’s admin/control machinery.
- Risks/study notes: register struct mixes big-endian words with single-byte fields; all status accesses must use the correct `ioread32be`/`iowrite32be` or equivalent helpers.
