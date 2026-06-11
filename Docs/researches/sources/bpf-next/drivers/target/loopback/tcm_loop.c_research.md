# Research: sources/bpf-next/drivers/target/loopback/tcm_loop.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/loopback/tcm_loop.c`
- Purpose: implements the loopback fabric module that presents target-core objects as local SCSI devices through a synthetic bus/HBA/TPG/session model and ConfigFS fabric ops.
- Important symbols/config: `tcm_loop_queuecommand` maps incoming `scsi_cmnd` into `se_cmd` submission; `tcm_loop_issue_tmr` and EH handlers bridge SCSI error handling to target-core TMRs; ConfigFS plumbing (`tcm_loop_make_scsi_hba`, `tcm_loop_make_naa_tpg`, nexus store/show handlers, transport status handlers) creates/removes emulated HBAs and target ports; `loop_ops` registers the target fabric contract.
- Dependencies/integration/risk/study: depends on SCSI midlayer, blk-mq, ConfigFS, and target-core fabric/session APIs; module params (`nr_hw_queues`, `can_queue`, `cmd_per_lun`) shape host behavior; risks are mostly lifecycle/concurrency related, especially around reset handling, async completion work flushing in `tcm_loop_target_reset`, and the many ConfigFS mutation paths that alter live HBA/TPG/nexus state.
