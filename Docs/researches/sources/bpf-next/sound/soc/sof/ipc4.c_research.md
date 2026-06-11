# Research: sources/bpf-next/sound/soc/sof/ipc4.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/ipc4.c`
- Purpose: core SOF IPC4 transport/runtime layer, covering reply decoding, message TX/RX, large-config chunking, notification handling, PM hooks, and IPC4 ops registration.
- Important symbols/configuration: `ipc4_status[]` maps firmware status codes; `sof_ipc4_check_reply_status()` translates them to Linux `errno`; `sof_ipc4_tx_msg()` and `sof_ipc4_set_get_data()` implement normal and chunked IPC4 traffic; `sof_ipc4_rx_msg()` handles FW-ready, log-buffer, exception, resource, and module notifications; `ipc4_ops` is the integration vtable.
- Dependencies/integration: wired into generic SOF via `struct sof_ipc_ops`; depends on IPC4 headers/macros, topology/PCM/fw-loader/mtrace ops, mailbox helpers from `ops.h`, and SOF power-state handling.
- Risks: large-config GET is subtle because some GETs also need TX payload, forcing temporary buffer duplication; notification payload growth uses `krealloc()` and a second mailbox read; debug logging behavior changes materially with `CONFIG_SND_SOC_SOF_DEBUG_VERBOSE_IPC`; `sof_ipc4_mic_privacy_state_change()` ignores the send result.
- Study notes: start from `ipc4_ops`, then trace `tx_msg` -> `ipc4_wait_tx_done` -> `get_reply`, and separately `rx_msg` for async firmware behavior.
