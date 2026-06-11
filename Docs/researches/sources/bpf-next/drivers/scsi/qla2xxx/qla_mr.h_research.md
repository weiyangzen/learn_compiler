# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_mr.h

Source group: `group-003264-fc1718bd2f34`
Grouped report: `Docs/researches/groups/group-003264-fc1718bd2f34_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_mr.h`

- Purpose: FX00 hardware/firmware ABI header. It defines IOCB wire layouts, discovery/config payload structs, register offsets/macros, firmware state constants, thermal/timer constants, and the per-adapter `mr_data_fx00` state block.
- Important symbols: IOCB structs include `cmd_type_7_fx00`, `sts_entry_fx00`, `multi_sts_entry_fx00`, `tsk_mgmt_entry_fx00`, `abort_iocb_entry_fx00`, `ioctl_iocb_entry_fx00`, and `fxdisc_entry_fx00`. Discovery/config payloads include `qlafx00_tgt_node_info`, `port_info_data`, `host_system_info`, `register_host_info`, and `config_info_data`. Hardware access is driven by macros like `QLAFX00_SET_HST_INTR`, `QLAFX00_CLR_INTR_REG`, `QLAFX00_ENABLE_ICNTRL_REG`, and `QLAFX00_GET_TEMPERATURE`.
- Dependencies: includes `qla_dsd.h` for DSD descriptors and depends on externally defined qla/scsi types such as `fc_port_t`, `struct scsi_lun`, `WWN_SIZE`, and register-access helpers.
- Integration role: `qla_mr.c` uses these definitions as the binary contract with firmware and MMIO space. Struct field order, packing, and constant values directly control what is written into request rings and how responses/AENs are decoded.
- Risks: these are protocol-critical layouts with mixed endian fields and packed structs; mistakes in field size/order would silently corrupt firmware interaction. The one-element DSD arrays in `fxdisc_entry_fx00` are deliberate and require continuation handling by the caller. Temperature conversion and interval constants are embedded policy, not just description.
- Study notes: the fastest way to understand the header is to line up each struct with its builder/parser in `qla_mr.c`, especially `cmd_type_7_fx00` with `qlafx00_start_scsi()` and `fxdisc_entry_fx00` with `qlafx00_fxdisc_iocb()`.
