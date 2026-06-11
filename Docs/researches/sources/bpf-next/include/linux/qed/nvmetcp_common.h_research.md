# Research: sources/bpf-next/include/linux/qed/nvmetcp_common.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/nvmetcp_common.h`
NVMe/TCP firmware HSI closely modeled on the iSCSI/TCP path: function init/offload/update/termination ramrods, WQE/CQE formats, EQE opcodes, task contexts for multiple storms, and doorbell format. Important symbols are `nvmetcp_spe_func_init`, `nvmetcp_conn_offload_params`, `nvmetcp_wqe`, `nvmetcp_fw_cqe`, `e5_nvmetcp_task_context`, and the task/offload enums. Dependencies include `tcp_common.h`, Linux `nvme-tcp.h`, shared `common_hsi.h` types (`regpair`, `tcp_ulp_connect_done_params`, db enums), and storage/SCSI init structs referenced through members. Risks are similar to iSCSI but with partial placeholder/reserved areas and E5-specific task-context padding; study the separation between generic TCP offload fields and the NVMe/TCP section when tracing connection bring-up.
