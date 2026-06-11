# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.h`
- Purpose: small public header for the TMR implementation.
- Important symbols/config: prototypes for abort/reset/TASK_REASSIGN handling and post-processing (`iscsit_tmr_post_handler`, `iscsit_check_task_reassign_expdatasn`).
- Dependencies/integration/risk/study: deliberately minimal; the interesting behavior lives in the `.c` file, but this header marks the cross-file API surface used by login/command execution paths.
