# Research: sources/bpf-next/include/linux/qed/fcoe_common.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/fcoe_common.h`
FCoE firmware HSI defining task contexts, protection/DIF metadata, queue elements, offload ramrods, and per-storm aggregate/state contexts. Important pieces are the composite `struct fcoe_task_context`, the Y/T/M/U storm AG/ST context blocks, `fcoe_conn_offload_ramrod_data`, `fcoe_wqe`, `fcoe_db_data`, and stats structs. Dependencies are heavy on shared storage/RDMA-style primitives from `common_hsi.h` (`regpair`, `rdif_task_context`, `tdif_task_context`, `timers_context`) plus externally defined SCSI types referenced but not shown here (`scsi_sgl`, `scsi_sgl_params`, `scsi_cached_sges`, `scsi_init_func_*`). Main risks are ABI fragility in large nested task-context layouts and DIF/protection handling; reserved bits, sequence-recovery state, and SGL mode flags look especially important when debugging firmware-task mismatches.
