# Research: sources/bpf-next/include/scsi/scsi_host.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_host.h`
Purpose: central SCSI host adapter template and runtime host object definitions. Important symbols are `struct scsi_host_template`, `struct Scsi_Host`, timeout action enum, host states, transport/protection capability helpers, allocation/add/remove/block/unblock APIs, and template helper macros like `DEF_SCSI_QCMD`. Dependencies are device core, blk-mq, workqueues, mutexes, and base SCSI definitions. Integration role: LLDDs instantiate hosts through this API, provide queuecommand/EH/configuration callbacks, and expose transport/queue/DMA capabilities to the midlayer. Risks/study notes: this header documents required vs optional template callbacks in detail; queueing semantics around `queuecommand`, `commit_rqs`, reserved commands, and host blocking are critical; `hostdata[]` and `shost_data` are separate extension areas with different ownership.
