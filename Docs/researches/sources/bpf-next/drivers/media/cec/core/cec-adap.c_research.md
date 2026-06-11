# Research: sources/bpf-next/drivers/media/cec/core/cec-adap.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-adap.c`
- Purpose: main CEC adapter runtime engine: event/message queueing, transmit state machine, reply matching, logical-address claiming, physical-address/configuration changes, and high-level protocol auto-responses.
- Important symbols: queue helpers `cec_queue_event_fh`, `cec_queue_msg_fh`, `cec_queue_msg_monitor`, thread entry `cec_thread_func`, completion/cancel paths `cec_data_completed`/`cec_data_cancel`, RX/TX entry points `cec_received_msg_ts` and `cec_transmit_done_ts`, configuration flow `cec_claim_log_addrs`/`cec_config_thread_func`, and mode/reference helpers `cec_monitor_all_cnt_inc/dec`, `cec_monitor_pin_cnt_inc/dec`.
- Dependencies/integration: uses `struct cec_adapter`/`cec_fh` internals from `cec-priv.h`, DRM EDID/connector helpers, CEC op helpers from media headers, wakequeues/completions/kthreads, and optional RC integration in `cec_receive_notify`.
- Risks: heavy concurrency around `adap->lock`, per-filehandle locks, delayed work, and kthread wakeups; queue overflow deliberately drops old entries and sets loss events; reply matching and auto-abort behavior are protocol-sensitive and easy regression points.
- Study notes: this file defines the core control plane. Trace `cec_transmit_msg_fh` -> `cec_thread_func` -> driver `adap_transmit` -> `cec_transmit_done_ts`, and `cec_received_msg_ts` -> reply matching -> `cec_receive_notify` for end-to-end behavior.
