# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.c`
- Purpose: implements iSCSI task management request handling, especially `ABORT_TASK`, warm/cold reset authorization, and ERL=2 `TASK_REASSIGN` connection recovery.
- Important symbols/config: `iscsit_tmr_abort_task` validates `RefTaskTag`/`RefCmdSN`; `iscsit_tmr_task_reassign` validates ERL, recovery ownership, segment length compatibility, and LUN; `iscsit_check_task_reassign_expdatasn` plus `iscsit_task_reassign_prepare_*` / `*_complete_*` adjust command/R2T/DataIN state before and after reassignment.
- Dependencies/integration/risk/study: tightly coupled to command lists, sequence/PDU bookkeeping, R2T tracking, transport execution, and session recovery lists from util/ERL code; risks are subtle correctness bugs in recovery counters (`r2t_offset`, `write_data_done`, `seq_send_order`, `acked_data_sn`) and differing behavior across `DataSequenceInOrder` / `DataPDUInOrder` combinations; this file is worth reading together with sequence-list and util queue code.
