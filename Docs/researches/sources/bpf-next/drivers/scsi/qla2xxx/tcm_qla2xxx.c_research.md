# Research: sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.c

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.c`
- Purpose: TCM fabric module for qla2xxx target mode, bridging Linux target core/configfs with qla2xxx low-level target support.
- Important symbols/config: WWN parsers/formatters; command lifecycle hooks (`tcm_qla2xxx_get_cmd`, `*_free_cmd`, `*_handle_cmd`, `*_handle_data`); session mapping helpers for S_ID and loop ID; `tcm_qla2xxx_template` callback table; `target_core_fabric_ops` instances for base and NPIV fabrics.
- Dependencies: target core (`target_core_base.h`, `target_core_fabric.h`), configfs, qla target header/ABI, `fc_vport` NPIV support, btree maps, workqueues, and many qlt_* entry points exported by qla2xxx.
- Integration role: owns configfs-visible WWNs/TPGs, builds `se_session` objects for initiators, translates ATIO/TMR traffic into target-core commands, and translates target-core completions back into CTIO/TM responses through `qlt_*`.
- Risks: concurrency is significant. Several helpers require `ha->tgt.sess_lock` or hardware lock to be held; session maps are updated in multiple tables; frees are deferred to a workqueue because release callbacks cannot tear objects down inline. WWN parsing is strict and format-sensitive.
- Study notes: read in this order: WWN parsing, `tcm_qla2xxx_template`, lport/tpg creation, session map maintenance, then command/TMR paths. The `BUILD_BUG_ON` block at module init is important: it enforces the wire-layout assumptions from `qla_target.h`.
