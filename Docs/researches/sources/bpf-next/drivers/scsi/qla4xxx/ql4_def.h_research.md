# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_def.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_def.h`
- Purpose: central qla4xxx driver header containing includes, device IDs, common macros, core structs, flags, inline helpers, and the `isp_operations` abstraction.
- Important symbols/config: device-family predicates (`is_qla40XX`, `is_qla80XX`, etc.); `struct scsi_qla_host`; `struct isp_operations`; DPC/adapter flags; queue sizing/timeouts; `struct srb`, `struct ddb_entry`, `struct qla4_83xx_reset_template` embedding; helpers like `ql4xxx_reset_active()`.
- Dependencies: pulls together most of the qla4xxx private header stack (`ql4_dbg.h`, `ql4_nx.h`, `ql4_fw.h`, `ql4_nvram.h`, `ql4_83xx.h`) plus SCSI/iSCSI kernel APIs.
- Integration role: the main internal API and state definition for the entire qla4xxx module. Almost every source here depends on this header for host state, flags, and helper predicates.
- Risks: very large shared header means broad coupling; many fields are mutable across IRQ, worker, and reset contexts; correctness depends on consistent flag semantics and locking not expressed by the type system.
- Study notes: start with `struct scsi_qla_host`, then `struct isp_operations`, then the inline family/lock/reset helpers. This header is the index into the qla4xxx codebase.
