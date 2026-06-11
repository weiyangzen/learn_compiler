# Research: sources/bpf-next/fs/ocfs2/stackglue.h

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/stackglue.h`
- Purpose: shared OCFS2 cluster-stack API and ABI surface between filesystem code and stack plugins.
- Key types: `ocfs2_protocol_version`, `ocfs2_dlm_lksb`, `ocfs2_locking_protocol`, `ocfs2_cluster_connection`, `ocfs2_stack_operations`, and `ocfs2_stack_plugin`.
- Important constants: synthetic `DLM_LKF_LOCAL`, local shadows of `GROUP_NAME_MAX` and `CLUSTER_NAME_MAX`, and the `ocfs2_dlm_lksb` union that reserves enough space for either legacy or fs/dlm lock-status layouts plus LVB storage.
- Integration role: declares the exported cluster lifecycle (`ocfs2_cluster_connect/disconnect/...`), DLM wrappers, plock helpers, protocol-version setter, and plugin register/unregister hooks.
- Risks: several constants explicitly shadow external/internal definitions, so header drift would be dangerous; the `ocfs2_dlm_lksb` layout is relied on by low-level stack code and on-heap inode embedding, so structural changes are ABI-sensitive.
- Study note: this header is the map for how OCFS2 proper stays stack-agnostic while stack drivers handle transport- and DLM-specific details.
