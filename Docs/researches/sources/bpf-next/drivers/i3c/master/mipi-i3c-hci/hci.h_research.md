# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci.h`
- Purpose: central private header for the HCI driver family.
- Important symbols: `W0_MASK`..`W3_MASK` and bit helpers for descriptor layout; register access macros `reg_read/write/set/clear`; core structs `i3c_hci`, `hci_xfer`, `hci_io_ops`, `i3c_hci_dev_data`.
- Integration role: binds the whole subsystem together. `i3c_hci` stores MMIO section bases, backend vtables, shadow DAT state, version/capability info, quirks, and synchronization objects. `hci_xfer` is the cross-backend transfer object shared by core, PIO, DMA, and command formatters.
- ABI/config relevance: quirk bits (`HCI_QUIRK_*`) steer backend selection, PM behavior, AMD tuning, and raw CCC handling; exported helpers like `i3c_hci_process_xfer()` are the common execution path.
- Risks/study notes: `hci_xfer` overlays PIO- and DMA-specific fields in a union, so backend assumptions matter; command descriptor array is fixed at four words to accommodate v2, with v1 using only a prefix.
