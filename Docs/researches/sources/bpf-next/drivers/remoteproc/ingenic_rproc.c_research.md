# Research: sources/bpf-next/drivers/remoteproc/ingenic_rproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/ingenic_rproc.c`
- Purpose: minimal remoteproc driver for Ingenic JZ47xx VPU/AUX core, handling clock enablement, reset/start/stop via AUX control registers, direct MMIO memory windows, and simple IRQ-driven vring notification.
- Important symbols/config: `struct vpu` stores AUX register base, two clocks (`"vpu"`, `"aux"`), IRQ, and a fixed memory map (`tcsm0`, `tcsm1`, `sram`); `ingenic_rproc_ops` only implements prepare/unprepare/start/stop/kick/`da_to_va`.
- Dependencies/integration: uses named platform resources for `"aux"` and each memory bank, `devm_clk_bulk_get`, and a single IRQ requested `IRQF_NO_AUTOEN`; remoteproc firmware loading relies on generic ELF loader over `da_to_va`.
- Risks/study notes: no custom parse/load logic, no crash recovery path beyond vring IRQs, and no mailbox/resource-table handling; `auto_boot` is globally controlled by module parameter, so behavior is system-wide rather than per-device.
