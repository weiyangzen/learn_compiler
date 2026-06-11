# Research: sources/bpf-next/drivers/eisa/virtual_root.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/eisa/virtual_root.c`
- Purpose: fallback synthetic EISA root for systems without a discoverable hardware bridge.
- Important symbols: `eisa_root_dev` platform device, `eisa_bus_root`, module param `force_probe`, and `virtual_eisa_root_init()` via `device_initcall`.
- Integration/deps: registers a platform device, points the root resource at global `ioport_resource`, and then calls `eisa_root_register()`. `force_probe` defaults to 1 when VLB priming is enabled, otherwise 0.
- Risks/study notes: if a real bridge registered first, this silently unregisters itself and returns failure. The code assumes x86-style legacy I/O topology; that matches the Kconfig restriction.
