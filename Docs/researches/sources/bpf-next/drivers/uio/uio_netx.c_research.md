# Research: sources/bpf-next/drivers/uio/uio_netx.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/uio/uio_netx.c`
- Purpose: PCI UIO driver for specific Hilscher NetX/NetPLC/PLX-based fieldbus cards, exposing dual-port memory and a simple userspace-managed interrupt model.
- Important symbols: PCI IDs for Hilscher/PLX variants; `DPM_HOST_INT_EN0`, `DPM_HOST_INT_STAT0`, `DPM_HOST_INT_MASK`, `DPM_HOST_INT_GLOBAL_EN`; `netx_handler()`, `netx_pci_probe()`, `netx_pci_remove()`.
- Dependencies/integration: uses PCI core, `ioremap()`, and UIO core; probe selects BAR 0 or 2 depending on matched device and registers one `uio_info` mapping plus shared IRQ handler.
- Risks/study notes: interrupt handling is minimal and simply clears global enable; probe returns `-ENODEV` for most failures instead of preserving root cause; manual `iounmap`/region cleanup is symmetric but not devm-managed beyond the `uio_info` allocation.
