# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.c`
- Purpose: implements the MUX data/control codec: builds ACB/ADB/ADGH frames, decodes downlink command/data blocks, handles flow control/credits, and schedules UL encoding work.
- Important symbols: `ipc_mux_dl_decode`, `ipc_mux_dl_acb_send_cmds`, `ipc_mux_ul_trigger_encode`, `ipc_mux_ul_data_encode`, `ipc_mux_ul_adb_finish`, `ipc_mux_ul_encoded_process`, helpers for ADGH/ADB/QLTH/FCTH decode.
- Dependencies/integration: uses IMEM task queue, WWAN receive/flow-control hooks, PCIe skb allocation/free, and session state from `iosm_mux`; it is the performance-critical packet path.
- Risks: extensive pointer arithmetic over skb payloads and variable-length tables; several decode paths rely on minimal bounds checks plus `array_index_nospec`; UL flow accounting (`ul_flow_credits`, `ul_data_pend_bytes`) is stateful and easy to desynchronize under error paths.
- Study notes: separate lite mode (`ADGH`, `MUX_SIG_CMDH`, QLT/FCT) from aggregation mode (`ADBH/ADTH/ACBH`); the send path batches per-session queues round-robin and is worth tracing with flow-control thresholds in hand.
