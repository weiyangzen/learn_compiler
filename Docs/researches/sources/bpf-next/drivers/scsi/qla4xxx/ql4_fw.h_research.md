# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_fw.h

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_fw.h`

- Purpose: core hardware/firmware ABI header for qla4xxx. It defines MMIO register layouts, mailbox opcodes/statuses, flash/NVRAM structures, firmware control blocks, device database entries, IOCB wire formats, and minidump/statistics payloads.
- Important symbols: `struct isp_reg`, `struct device_reg_82xx`, `struct device_reg_83xx`, `set_rmask()/clr_rmask()`, mailbox command constants like `MBOX_CMD_*`, async event constants `MBOX_ASTS_*`, `struct addr_ctrl_blk`, `struct dev_db_entry`, IOCB structs (`command_t3_entry`, `status_entry`, `passthru0`, `mbox_cmd_iocb`), and `struct qla4_8xxx_minidump_template_hdr`.
- Dependencies/configuration: relies on Linux endian types (`__le32`, `uint16_t`/`uint32_t`), SCSI types like `struct scsi_lun`, and bit macros (`BIT_0`, etc.). Several fields are explicitly firmware-endian or byte-layout sensitive.
- Integration role: every other file in this subset consumes these definitions to program registers, build DMA buffers, interpret mailbox/AEN responses, and decode queue entries. This file is effectively the contract between the driver and firmware across 40xx/82xx/83xx families.
- Risks: many structs are ABI-fragile and must match firmware exactly; `union external_hw_config_reg` uses bitfields with an in-file FIXME about endianness/platform issues; several constants are duplicated (`MBOX_CMD_SET_PORT_CONFIG`, `MBOX_ASTS_SUBNET_STATE_CHANGE`), which is harmless if identical but signals maintenance drift.
- Study notes: separate “MMIO register blocks” from “DMA payload structs” when reading this driver. `addr_ctrl_blk` and `dev_db_entry` are the key firmware-owned configuration/state objects; IOCB structs are the I/O data path; flash/NVRAM structs are persistent config/boot metadata.
