# Research: sources/bpf-next/drivers/usb/host/ehci-mem.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-mem.c`
- Purpose: DMA-backed memory allocation and cleanup for EHCI scheduling structures: QTDs, QHs, ITDs, SITDs, periodic frame list, and shadow tables.
- Important symbols/config: alloc/free/init helpers for `ehci_qtd` and `ehci_qh`, `qh_destroy()`, `ehci_mem_init()`, and `ehci_mem_cleanup()`.
- Dependencies/integration: directly included into `ehci-hcd.c`; uses DMA pools for hardware-visible descriptors and coherent memory for the periodic schedule; respects `ehci->use_dummy_qh` when pre-filling the periodic list.
- Risks: cleanup assumes structures are fully unlinked; periodic list layout differs when dummy QH mode is enabled; DMA alignment and 4K-boundary constraints are hard-coded in pool creation.
- Study notes: this file defines the memory model behind EHCI scheduling; understanding `ehci->async`, `ehci->dummy`, `periodic`, and `pshadow` here makes the debug/scheduler code easier to follow.
