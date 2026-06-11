# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7.c`
- Purpose: top-level Intel IPU7 PCI driver. It binds the PCI function, selects per-generation static platform data (`ipu7*_*_ipdata`), initializes ISYS/PSYS auxiliary bus devices plus MMUs, loads CPD firmware, maps firmware code, wires IRQ/reset/PM, and tears everything down.
- Important symbols/config: large `ipu7p5_*`, `ipu7_*`, `ipu8_*` `ipu_isys_internal_pdata`/`ipu_psys_internal_pdata` tables encode MMU/ZLX/UAO topology, CDC FIFO tuning, DMEM/SPC offsets, and CSI GPREG base; `ipu7_*_buttress_ctrl` describes per-subsystem power/workpoint registers; `ipu_internal_pdata_init()` patches shared fields like CSI port offsets and stream count.
- Dependencies/integration: depends on buttress, bus, MMU, CPD, DMA, bridge, and platform register headers. `ipu7_isys_init()`/`ipu7_psys_init()` create `ipu7_bus_device`s and `ipu7_mmu_init()` instances; `ipu7_pci_probe()` coordinates firmware validation/authentication and runtime PM; `ipu7_dump_fw_error_log()` exports a buttress GP register snapshot for other IPU7 code.
- Risks: `ipu7_pci_tbl[]` advertises only `IPU7_PCI_ID` and `IPU7P5_PCI_ID` even though probe handles `IPU8_PCI_ID`, so IPU8 will not bind through normal PCI matching from this file alone. `ipu_internal_pdata_init()` mutates global static pdata, which is awkward for multi-device concurrency. Secure/non-secure firmware paths rely on state set elsewhere. `is_es` is read from firmware node but unused.
- Study notes: the bulk of the file is hardware description, not control flow. The critical runtime path is `probe -> buttress init -> firmware request/validate -> isys/psys auxdev init -> fw code mapping/auth -> runtime PM enable`. Error unwinding is manual and worth tracing carefully.
