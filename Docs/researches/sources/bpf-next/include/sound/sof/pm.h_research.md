# Research: sources/bpf-next/include/sound/sof/pm.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/pm.h`
Purpose: SOF IPC ABI for power-management context save/restore, core enable, and gating. Key structs are `sof_ipc_pm_ctx_elem`, `sof_ipc_pm_ctx`, `sof_ipc_pm_core_config`, and `sof_ipc_pm_gate`; depends on the SOF base header and host-buffer type. Integration role: firmware suspend/resume plumbing depends on the packed layout and `num_elems` semantics being handled consistently.
