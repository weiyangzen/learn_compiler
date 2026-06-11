# Research: sources/bpf-next/drivers/firewire/init_ohci1394_dma.c

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/init_ohci1394_dma.c`
- Purpose: very-early boot helper that scans PCI for OHCI-1394 controllers, maps BAR0 through a fixmap, resets/controllers them, waits for bus resets to settle, and enables physical DMA for remote debugging before the normal FireWire stack claims devices.
- Important symbols/config: `init_ohci1394_dma_early` is toggled by `early_param("ohci1394_dma", ...)`; `init_ohci1394_dma_on_all_controllers()` performs the raw PCI scan; `init_ohci1394_enable_physical_dma()` opens `PhyReqFilter{Hi,Lo}` and sets `PhyUpperBound` to `0xffff0000` (low 4 GiB).
- Dependencies: direct early-boot PCI config access via `read_pci_config()`/`early_pci_allowed()`, temporary MMIO mapping via `set_fixmap_nocache()`, and OHCI register definitions from `ohci.h`.
- Integration role: this is not the normal runtime driver path; it is a bootstrap path meant to leave hardware in a usable state until `drivers/firewire/ohci.c` and the rest of the stack take over.
- Risks/study notes: it intentionally enables wide-open physical DMA, so it is security-sensitive; it polls with fixed delays because interrupts are unavailable; it only scans buses `0..31` and assumes one OHCI controller per PCI device (`break` after first matching function), so discovery is intentionally minimal and early-boot-specific.
