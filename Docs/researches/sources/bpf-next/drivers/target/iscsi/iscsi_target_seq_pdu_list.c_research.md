# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.c`
- Purpose: builds per-command sequence/PDU metadata when `DataSequenceInOrder=No` or `DataPDUInOrder=No`, including ordered/random send-order assignment and lookup helpers used during recovery and data movement.
- Important symbols/config: `iscsit_build_pdu_and_seq_lists` is the public entry point; `iscsit_determine_counts_for_list` sizes arrays from `FirstBurstLength`, `MaxBurstLength`, immediate/unsolicited write settings, and `Max{Recv,Xmit}DataSegmentLength`; `iscsit_do_build_pdu_and_seq_lists` fills `iscsi_seq` / `iscsi_pdu` arrays and optionally randomizes order via `RANDOM_*` flags.
- Dependencies/integration/risk/study: depends on session ops, node attributes, and types from [`iscsi_target_seq_pdu_list.h`](#sourcesbpf-nextdriverstargetiscsiiscsi_target_seq_pdu_listh); read/write direction selects different MDSL fields and randomization flags; risks are off-by-one and state-coupling bugs in the `offset`/`burstlength`/`seq_no` loops, especially around immediate+unsolicited transitions and later TASK_REASSIGN recovery that assumes these arrays are correct.
