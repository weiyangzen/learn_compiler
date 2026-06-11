# Research: sources/bpf-next/drivers/scsi/qla4xxx/Makefile

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/Makefile`
- Purpose: object list and module assembly for `qla4xxx`.
- Important symbols/config: `qla4xxx-y := ... ql4_83xx.o ... ql4_bsg.o ...`; `obj-$(CONFIG_SCSI_QLA_ISCSI) += qla4xxx.o`.
- Dependencies: tied directly to `CONFIG_SCSI_QLA_ISCSI`.
- Integration role: shows `ql4_83xx`, `ql4_attr`, `ql4_bsg`, and debug code are linked into the single module.
- Risks: build composition only; feature reachability depends on config.
- Study notes: helpful for identifying what belongs to the core driver versus optional runtime paths.
