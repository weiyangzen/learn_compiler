# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_init.c

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_init.c`

- Purpose: adapter bring-up, firmware start/initialization, queue/ring setup, local state initialization, minidump buffer allocation, and DDB state-transition handling.
- Important symbols: `qla4xxx_init_rings`, `qla4xxx_get_sys_info`, `qla4xxx_fw_ready`, `qla4xxx_init_firmware`, `qla4xxx_start_firmware`, `qla4xxx_initialize_adapter`, `qla4xxx_ddb_change`, `qla4xxx_flash_ddb_change`, and `qla4xxx_login_flash_ddb`.
- Dependencies/configuration: uses mailbox helpers from `ql4_mbx.c`, NVRAM helpers from `ql4_nvram.c`, inline interrupt helpers, flash DMA reads, and `ha->isp_ops` for generation-specific PCI/fw operations.
- Integration role: this is the top-level orchestration file. `qla4xxx_initialize_adapter()` is the visible entry point: configure PCI, disable interrupts, start firmware, query firmware/system info, initialize local state, then initialize firmware control blocks and optionally rebuild DDB state.
- Risks: several chip checks use bitwise `|` instead of logical `||`; `qla4xxx_process_ddb_changed()` always returns `QLA_ERROR` regardless of success path; `qla4xxx_login_flash_ddb()` can reserve/map a firmware DDB index before `conn_open`, so failures can leave partially established software state.
- Study notes: the readiness path is firmware-state driven, not just reset-driven. `qla4xxx_fw_ready()` loops on `MBOX_CMD_GET_FW_STATE`, handles `CONFIG_WAIT` by pushing an IFCB, and has special DHCP/IPv6 wait heuristics before declaring the adapter usable.
