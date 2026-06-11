# Research: sources/bpf-next/include/linux/qed/iscsi_common.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/iscsi_common.h`
iSCSI firmware HSI covering defaults/limits, PDU header layouts, task contexts for all storms, connection offload/update ramrods, CQEs/EQEs, and queue element formats. Important symbols are the large `union iscsi_task_hdr`, `struct iscsi_task_context`, connection structs (`iscsi_conn_offload_params`, `iscsi_conn_update_ramrod_params`), CQE unions, and enums for opcodes, task types, ramrod IDs, EQE opcodes, and error types. Dependencies include `common_hsi.h` shared structs (`regpair`, TCP connect params, RDIF/TDIF contexts) plus unseen storage/TCP headers for `scsi_*` and `tcp_offload_params*`. Risks are high because protocol correctness depends on exact header encodings, many mode bits (target/initiator, digests, DIF-on-immediate), and large async error enums; study this file when mapping driver requests to FW task/CQE behavior.
