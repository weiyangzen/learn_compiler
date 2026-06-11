# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.h`
- Purpose: exposes NVMe/TCP task-initialization entry points behind `CONFIG_QED_NVMETCP`.
- Important symbols: prototypes for `init_nvmetcp_host_read_task()`, `init_nvmetcp_host_write_task()`, `init_nvmetcp_init_conn_req_task()`, and `init_cleanup_task_nvmetcp()`.
- Dependencies: includes the public/common NVMe/TCP and storage HSI headers needed by callers to supply the right task/PDU structures.
- Integration role: narrow ABI between the control-plane driver (`qed_nvmetcp.c`) and any caller that needs to prepare per-task context images.
- Risks: the `#else` branch intentionally declares nothing, so unconditional callers must already be shielded by config checks.
- Study notes: this header is thin by design; the behavior lives entirely in the `.c` implementation and is firmware-layout-sensitive.
