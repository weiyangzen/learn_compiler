# Research: sources/bpf-next/drivers/scsi/csiostor/csio_hw_chip.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw_chip.h`
- Purpose: chip-family abstraction layer. It defines T5/T6 device IDs, firmware filenames, memory window constants, interrupt descriptor format, and the `struct csio_hw_chip_ops` vtable used by hardware-specific implementations.
- Important symbols/config: `CSIO_HW_T5`, `CSIO_HW_T6`, firmware names `FW_FNAME_T5/T6`, config files `FW_CFG_NAME_T5/T6`, `MEMWIN_APERTURE`, `MEMWIN_BASE`, `struct intr_info`, and `struct fw_info`.
- Dependencies: depends on `csio_defs.h`, Chelsio firmware headers `t4fw_api.h` and `t4fw_version.h`, and PCI ID helpers/macros.
- Integration role: `csio_hw` stores a `chip_ops` pointer; code elsewhere delegates memory-window programming, PCIe interrupt-specific handling, flash config address lookup, MC/EDC memory reads, generic memory R/W, and debugfs external-memory exposure through this interface.
- Risks: only `extern struct csio_hw_chip_ops t5_ops` is declared here, so support breadth depends on other compilation units wiring the correct ops. Firmware/version macros are compile-time coupled to included Chelsio headers.
- Study notes: use this header as the map for what varies per ASIC generation; then compare `csio_hw_t5.c` against the interface to see the concrete responsibilities.
