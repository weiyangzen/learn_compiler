# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_attr.c

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_attr.c`
- Purpose: sysfs interface for qla4xxx, especially firmware dump binary access and host informational attributes.
- Important symbols/config: binary attribute `fw_dump`; read/write handlers toggle `AF_82XX_DUMP_READING` / `AF_82XX_FW_DUMPED` and may trigger reset-driven dump collection; standard `DEVICE_ATTR` show functions for firmware version, board/model info, load source, uptime, etc.
- Dependencies: qla4xxx core helpers such as `qla4xxx_alloc_fw_dump`, `qla4xxx_get_firmware_state`, `qla4xxx_about_firmware`, and 83xx reset-owner logic through `qla4_83xx_can_perform_reset`.
- Integration role: exposes operator-facing diagnostics and metadata through sysfs. The `fw_dump` binary file is the main dump retrieval control path in this subset.
- Risks: sysfs write interface multiplexes control values `0/1/2`; state is driven by adapter flags and device state, so concurrent reset/recovery can affect behavior.
- Study notes: the binary `fw_dump` path is more operationally important than the many show-only attributes.
