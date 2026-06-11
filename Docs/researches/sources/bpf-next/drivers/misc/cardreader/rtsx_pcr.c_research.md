# Research: sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.c`
- Purpose: Generic Realtek PCIe card-reader core driver. Handles PCI probe/remove, DMA/command engines, interrupt flow, power management, child MFD registration, and dispatch to chip-specific ops.
- Important symbols/config:
  - `rtsx_pci_ids[]` declares supported PCI IDs and drives chip selection.
  - Low-level transport APIs exported to subdrivers: `rtsx_pci_write_register`, `rtsx_pci_read_register`, PHY accessors, command queue/send, DMA SG transfer, PPBUF helpers, pull-control helpers.
  - `rtsx_pci_switch_clock()` is generic but dispatches to `rts5261_pci_switch_clock`, `rts5228_pci_switch_clock`, or `rts5264_pci_switch_clock` when needed.
  - Lifecycle: `rtsx_pci_probe()` allocates BAR mapping/coherent buffers/IRQ, then `rtsx_pci_init_chip()` selects per-chip params and `rtsx_pci_init_hw()` performs hardware bring-up.
  - PM paths: system suspend/resume plus runtime idle/suspend/resume coordinate power-down and reinit.
- Dependencies/integration:
  - Depends on chip init functions declared in `rtsx_pcr.h` and headers for specific chips (`rts5261.h`, `rts5264.h`, etc.).
  - Registers `mfd_cell` child device(s), notably SD/MMC.
  - Exports many symbols for sibling modules and child drivers.
- Risks:
  - Concurrency is nontrivial: IRQ handler, workqueue, completions, runtime PM, and spinlock/mutex domains overlap.
  - Command/DMA completions collapse several error modes into generic codes; hardware failure diagnosis depends on debug logs.
  - Chip-specific conditionals are spread across generic code (`PID_5261`, `PID_5264`, etc.), so behavior is not fully encapsulated in ops tables.
- Study notes: This is the control-plane hub. Read `rtsx_pcr_init_chip()`, `rtsx_pci_init_hw()`, `rtsx_pci_isr()`, and runtime PM functions first.
