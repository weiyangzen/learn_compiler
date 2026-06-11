# Research: sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.h

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.h`
- Purpose: private header for `fmh_gpib_core` hardware definitions and helpers.
- Important symbols: `struct fmh_priv` carries NEC7210 state plus DMA/FIFO resources and capability flags; `fifos_read()`/`fifos_write()` abstract 16-bit FIFO register access; `fmh_gpib_half_fifo_size()` derives the interrupt batching size from hardware burst length.
- Hardware/config definitions: placeholder PCI IDs `BOGUS_PCI_VENDOR_ID_FLUKE` / `BOGUS_PCI_DEVICE_ID_FLUKE_BLADERUNNER`; extended status register bits, FIFO register layout, FIFO status/control masks, and aux commands such as `AUX_RFD_HOLDOFF_ASAP`, `AUX_REQT`, `AUX_REQF`.
- Integration role: enables the `.c` file to share one codebase across platform and PCI transports, only varying MMIO base/offset setup.
- Risks: `static const int gpib_control_status_pci_resource_index;` is zero-initialized by C, which is legal but easy to miss; real hardware integration depends on external patching of bogus PCI IDs.
- Study notes: this header is the quickest map of what is custom versus inherited from NEC7210: extra registers, FIFO path, and custom aux/status semantics.
