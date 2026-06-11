# Research: sources/bpf-next/sound/soc/sof/ipc.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc.c`
- Purpose: generic SOF IPC core: initialize per-device IPC backend, marshal TX state, dispatch reply completion, and free IPC resources.
- Important symbols: `sof_ipc_send_msg()`, `sof_ipc_tx_message()`, `sof_ipc_tx_message_no_pm()`, `sof_ipc_set_get_data()`, `snd_sof_ipc_get_reply()`, `snd_sof_ipc_reply()`, `snd_sof_ipc_init()`, `snd_sof_ipc_free()`.
- Dependencies: selects `ipc3_ops` or `ipc4_ops` by `sdev->pdata->ipc_type`; requires backend `sof_ipc_ops` to provide tx/rx/data/reply/fw-loader/pcm/tplg hooks.
- Integration role: backend-agnostic control plane. Higher layers call generic helpers; lower IPC version backends implement `struct sof_ipc_ops`.
- Risks: `sof_ipc_send_msg()` assumes caller holds `tx_mutex`; misuse would corrupt `ipc->msg` state. Init hard-fails if any mandatory backend hooks are missing.
- Study notes: read this first to understand the contract implemented by `ipc3.c`; almost every IPC3 function plugs into a check performed here.
