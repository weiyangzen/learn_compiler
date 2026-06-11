# Research: sources/bpf-next/include/linux/qed/qed_iscsi_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_iscsi_if.h`
iSCSI client interface header exposing stats, device info, offload/update parameter structs, TID storage, async event callback type, and `qed_iscsi_ops`. Important symbols are `qed_iscsi_params_offload`, `qed_iscsi_params_update`, `qed_iscsi_tid`, and ops such as `start`, `offload_conn`, `update_conn`, `clear_sq`, `destroy_conn`, and `change_mac`. Dependencies are `qed_if.h` and, indirectly, the common iSCSI/TCP HSI types mirrored in the offload parameters. Integration role is the consumer-facing API over the lower-level iSCSI firmware layouts; risk is mismatched interpretation between these host-side parameter structs and the corresponding ramrod/task definitions in `iscsi_common.h`.
