# Research: sources/bpf-next/drivers/scsi/qla2xxx/Makefile

Source group: `group-003257-59a9d7d6a3ff`
Grouped report: `Docs/researches/groups/group-003257-59a9d7d6a3ff_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/Makefile`
Purpose: aggregates the `qla2xxx` driver objects and wires them to Kconfig selections.

Important symbols/configuration: `qla2xxx-y` lists the composite objects, including init/mbx/IOCB/ISR, debug/sysfs, target mode glue, template dumping, NVMe, and EDIF support; `obj-$(CONFIG_SCSI_QLA_FC)` builds `qla2xxx.o`; `obj-$(CONFIG_TCM_QLA2XXX)` builds `tcm_qla2xxx.o`.

Dependencies/integration: this is the module composition point showing that `qla_attr.o` and `qla_bsg.o` are part of the main FC driver, while `tcm_qla2xxx.o` is separate.

Risks/study notes: object list is the quickest map of major subsystems; changes here affect link-time feature inclusion and can silently alter runtime capability exposure.
