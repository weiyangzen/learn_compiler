# Research: sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/tcm_qla2xxx.h`
- Purpose: private data structures for the qla2xxx TCM fabric module.
- Important symbols/config: `TCM_QLA2XXX_NAMELEN`, `TCM_QLA2XXX_DEFAULT_TAGS`; `tcm_qla2xxx_nacl`, `tcm_qla2xxx_tpg_attrib`, `tcm_qla2xxx_tpg`, `tcm_qla2xxx_fc_loopid`, `tcm_qla2xxx_lport`.
- Dependencies: target core base types, Linux btree, and `qla_target.h`.
- Integration role: stores per-initiator ACL/session linkage, per-TPG attributes, and per-lport lookup structures used by `tcm_qla2xxx.c` to find sessions quickly by FC port ID or loop ID.
- Risks: `lport_loopid_map` is a large vmalloc’d 65536-entry table; `tpg_1` is a special singleton path for non-NPIV mode; `lport_qla_tgt` is embedded but visible use in this subset is limited.
- Study notes: pair these structs with the lookup/update functions in `tcm_qla2xxx.c` to understand ownership and lifetime.
