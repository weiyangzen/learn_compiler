# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_glbl.h

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_glbl.h`

- Purpose: global declaration header for the driver’s cross-file API surface.
- Important symbols: exported init/reset paths (`qla4xxx_initialize_adapter`, `qla4xxx_start_firmware`, `qla4xxx_hw_reset`), data-path hooks (`qla4xxx_send_command_to_isp`, `qla4xxx_process_response_queue`), mailbox/flash/NVRAM helpers, DDB/session helpers, and 82xx/83xx-specific operations.
- Dependencies/configuration: depends on opaque driver types from elsewhere (`struct scsi_qla_host`, `struct srb`, `struct ddb_entry`, `struct iscsi_cls_conn`, `struct bsg_job`) plus Linux IRQ typing.
- Integration role: this is the map of major subsystems. The driver uses `ha->isp_ops` plus these helpers to swap implementations across hardware generations while keeping a common call graph.
- Risks: the interface is broad and lightly encapsulated; several functions have long parameter lists (`qla4xxx_get_fwddb_entry`) or duplicate declarations (`qla4xxx_intr_handler`, `qla4xxx_disable_acb`, `qla4xxx_set_acb`, `qla4xxx_get_acb`), which suggests header sprawl and maintenance overhead.
- Study notes: use this file as an index. The main execution clusters visible here are adapter init/reset, mailbox control plane, IOCB data path, interrupt handling, DDB/session management, and 8xxx IDC/minidump support.
