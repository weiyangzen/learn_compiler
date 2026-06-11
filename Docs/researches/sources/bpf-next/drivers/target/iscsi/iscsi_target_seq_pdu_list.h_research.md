# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.h`
- Purpose: declares the internal data model for out-of-order iSCSI data handling: `iscsi_pdu`, `iscsi_seq`, and `iscsi_build_list`, plus related constants and helper prototypes.
- Important symbols/config: list-type constants (`PDULIST_*`, `PDUTYPE_*`, `SEQTYPE_*`), PDU receive state constants, randomization flags (`RANDOM_DATAIN_*`, `RANDOM_R2T_OFFSETS`), and per-entry fields like `seq_send_order`, `pdu_send_order`, `orig_offset`, `xfer_len`.
- Dependencies/integration/risk/study: included by recovery/util paths and sequence builder code; the structs are cacheline-aligned and function as runtime bookkeeping, not wire format; the main study point is how `seq_no`, `pdu_start`, and send-order fields are later consumed by TASK_REASSIGN and DataIN/DataOUT resend logic.
