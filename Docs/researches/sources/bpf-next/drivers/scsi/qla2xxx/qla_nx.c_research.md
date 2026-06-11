# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_nx.c

Source group: `group-003264-fc1718bd2f34`
Grouped report: `Docs/researches/groups/group-003264-fc1718bd2f34_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nx.c`

- Purpose: low-level support for QLA82xx/8044 adapters. It implements CRB/windowed register access, indirect memory/flash access, firmware loading from flash/blob, IDC/device-state coordination across PCI functions, interrupt handlers, watchdog/reset logic, option ROM updates, and minidump capture.
- Important symbols: address translation/windowing is built around `qla82xx_pci_get_crb_addr_2M()`, `qla82xx_pci_set_crbwindow_2M()`, `qla82xx_wr_32()`, and `qla82xx_rd_32()`, plus the static CRB mapping tables. Firmware boot uses `qla82xx_pinit_from_rom()`, `qla82xx_load_fw()`, `qla82xx_start_firmware()`, `qla82xx_fw_load_from_flash()`, and `qla82xx_fw_load_from_blob()`. Multi-function coordination centers on `qla82xx_idc_lock()`, `qla82xx_device_state_handler()`, `qla82xx_need_reset_handler()`, `qla82xx_need_qsnt_handler()`, and driver-active/reset-ready bit helpers. Operational paths include `qla82xx_intr_handler()`/MSI-X variants, `qla82xx_watchdog()`, `qla82xx_abort_isp()`, and `qla82xx_md_collect()`.
- Dependencies: uses PCI MMIO, firmware blob loading, DMA/vmalloc, qla core reset/discovery/error-handling helpers, and many hardware constants/macros from other qla headers. It also shares behavior with 8044 paths through conditionals and external `qla8044_*` helpers.
- Integration role: this file is the adapter backend for 82xx-class devices. Higher-level qla2xxx code calls into it for register access, bring-up, reset ownership, interrupt servicing, flash maintenance, and dump collection.
- Risks: very stateful and hardware-specific. CRB/ROM/IDC semaphores can time out or deadlock recovery. Many paths depend on magic addresses and implicit hardware sequencing. Flash update helpers are destructive if protection/erase/write ordering fails. Minidump processing trusts template metadata and selectively skips unsupported entries.
- Study notes: a useful map is `qla82xx_iospace_config()` -> `qla82xx_pci_config()` -> `qla82xx_load_risc()`/`qla82xx_device_state_handler()` for bring-up, then `qla82xx_watchdog()`/`qla82xx_abort_isp()` for recovery. For deep hardware work, read CRB windowing first, then firmware load, then IDC state handling.
