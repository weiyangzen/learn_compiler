# Research: sources/bpf-next/drivers/parisc/dino.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/dino.c`
- Purpose: PCI host bridge / card-mode controller driver for Dino/Cujo, including config-space access, port I/O access, IRQ demuxing, and bus/resource setup.
- Important symbols/config: `struct dino_device` embeds `pci_hba_data`, interrupt state, GSC IRQ routing, and per-line Linux IRQ mapping; `dino_cfg_read/write()` and generated `dino_in*/out*()` provide accessors; `dino_isr()` demuxes Dino IRR/ILR state; `dino_fixup_bus()` performs bus-specific fixups, resource assignment, IRQ assignment, and card-mode handling; `dino_probe()` chooses card vs bridge initialization and creates the root PCI bus.
- Dependencies: GSC IRQ support, PCI core root-bus creation/scanning, CCIO resource helpers, parisc hardware IDs, optional Tulip/Cirrus fixups.
- Integration role: this is the central PCI bridge implementation for many PA-RISC systems, linking firmware-discovered parisc devices to Linux PCI enumeration, IRQ mapping, and MMIO/port-space management.
- Risks: many hardware quirks are encoded inline, including address stepping avoidance, Cujo 2.0 workaround, card-mode resource assumptions, and unassigned IRQ repair; global `dino_current_bus` assumes single-threaded scanning; some failure paths detach devices by mutating bus lists directly.
- Study notes: separate the concerns: config/port accessors, IRQ chip/demux, card-vs-bridge init, PCI bus fixups. Compare resource handling with `ccio-dma.c` and `iommu.h`.
