# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_driver.h

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_driver.h`
- Purpose: local public header for the `efct` driver’s top-level object model and constants.
- Key definitions: driver identity (`EFCT_DRIVER_NAME`, `EFCT_DRIVER_VERSION`), default filter string, ISR time budget, SGL/watermark constants, PCI BAR/interrupt limits, and firmware-write buffer size.
- Main structs: `efct_intr_context` couples interrupt vector index to `struct efct`; `struct efct` is the central per-adapter object containing PCI/MMIO handles, MSI-X state, transport/library/hardware objects, target settings, path lookup xarray, and debugfs/session metadata; `efct_fw_write_result` carries async firmware-write completion state.
- Dependencies: pulls in shared `efc_common.h`, `efclib.h`, and local `efct_hw.h`, `efct_io.h`, `efct_xport.h`.
- Integration role: binds together hardware, libefc, and target-facing layers through one common adapter structure used throughout the subsystem.
- Risks: `struct efct` is large and cross-layer, so ownership boundaries are broad; changes here ripple widely. `MAX_PCI_INTERRUPTS` statically caps `intr_context[]` at 16, so hardware/`efct_hw_setup()` must stay within that bound.
- Study notes: use this header to decode fields touched in `efct_driver.c`; it is the quickest map of what the rest of the efct subsystem likely contains.
