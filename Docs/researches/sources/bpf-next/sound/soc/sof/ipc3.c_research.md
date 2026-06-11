# Research: sources/bpf-next/sound/soc/sof/ipc3.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/ipc3.c`
- Purpose: full IPC3 transport backend: TX/RX, reply parsing, FW ready handling, runtime notifications, large control chunking, PM IPC helpers, and registration of `ipc3_ops`.
- Important symbols: verbose logger `ipc3_log_header()`, `sof_ipc3_get_reply()`, `ipc3_wait_tx_done()`, `sof_ipc3_tx_msg()`, `sof_ipc3_set_get_data()`, FW metadata helpers `sof_ipc3_get_ext_windows()` / `sof_ipc3_get_cc_info()` / `sof_ipc3_validate_fw_version()`, `ipc3_fw_ready()`, RX handlers (`ipc3_stream_message()`, `ipc3_comp_notification()`, `ipc3_trace_message()`, `sof_ipc3_do_rx_work()`, `sof_ipc3_rx_msg()`), PM helpers (`sof_ipc3_set_core_state()`, `sof_ipc3_ctx_save/restore()`, `sof_ipc3_set_pm_gate()`), and exported `ipc3_ops`.
- Dependencies: generic IPC core in `ipc.c`, topology/PCM/tracing/loader ops, mailbox/block-read helpers, firmware window metadata, client dispatcher, and DSP power-state APIs.
- Integration role: concrete implementation of `struct sof_ipc_ops` for IPC type 3, plugged into `snd_sof_ipc_init()`.
- Risks: reply buffer sizing and timeout handling are critical; timeouts trigger firmware exception handling. Large control transfers are chunked manually and depend on correct header sizing/type selection. First-boot logic gates version checks, window parsing, and reply-buffer allocation.
- Study notes: `ipc3_ops` at the bottom is the summary. The transport path is `sof_ipc_tx_message()` -> `sof_ipc3_tx_msg()` -> `sof_ipc_send_msg()` plus IRQ-driven reply completion handled via RX path and `snd_sof_ipc_reply()`.
