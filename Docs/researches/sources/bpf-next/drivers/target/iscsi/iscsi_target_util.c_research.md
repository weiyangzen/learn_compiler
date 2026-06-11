# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_util.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_util.c`
- Purpose: large shared utility layer for iSCSI command/R2T queueing, session/connection refcount-style usage tracking, timers (NOP-IN/login), socket send/recv helpers, login-stat accounting, and command sequencing by CmdSN.
- Important symbols/config: R2T helpers (`iscsit_add_r2t_to_list`, `iscsit_get_holder_for_r2tsn`), command allocation/freeing (`iscsit_allocate_cmd`, `iscsit_free_cmd`), queue APIs for immediate/response work, `iscsit_sequence_cmd` with `CmdSN` ordering, timer handlers for NOP and login timeouts, and low-level `rx_data` / `tx_data`.
- Dependencies/integration/risk/study: this is glue across almost the entire iSCSI target stack and relies on caches, work queues, timers, connection/session locks, target-core tag allocation, and transport callbacks; risks are concurrency-heavy: queue count accounting, double cleanup paths in `iscsit_free_cmd`, timer-stop races, and the unusual lock drop/reacquire inside `iscsit_add_r2t_to_list`; study it alongside command lifecycle and recovery code.
