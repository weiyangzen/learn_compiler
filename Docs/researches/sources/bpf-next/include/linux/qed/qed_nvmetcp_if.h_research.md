# Research: sources/bpf-next/include/linux/qed/qed_nvmetcp_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_nvmetcp_if.h`
NVMe/TCP client interface, parallel to `qed_iscsi_if.h`, exposing device info, TID storage, offload/update parameters, task/SGL helper structs, callbacks, and `qed_nvmetcp_ops`. Important symbols are `qed_nvmetcp_params_offload`, `qed_nvmetcp_params_update`, `nvmetcp_task_params`, `storage_sgl_task_params`, and init helpers for read/write/ICReq/cleanup task construction. Dependencies are `qed_if.h`, `storage_common.h`, and `nvmetcp_common.h`; some protocol header sizes come directly from Linux NVMe/TCP types. Integration role is both control-plane API and task-build helper surface for the NVMe/TCP upper layer; risks are around keeping IO/task builder assumptions synchronized with firmware WQE/task-context formats and digest/max-IO configuration.
