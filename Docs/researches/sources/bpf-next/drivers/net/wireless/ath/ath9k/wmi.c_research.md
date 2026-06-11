# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/wmi.c

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/wmi.c`
Purpose: WMI transport implementation for ath9k_htc firmware control/event exchange over HTC endpoints. Important symbols: `ath9k_init_wmi()`, `ath9k_wmi_connect()`, `ath9k_wmi_cmd()` synchronous request/response flow, `ath9k_wmi_ctrl_rx()` event-vs-response demux by command-id high bit, and `ath9k_wmi_event_tasklet()` dispatch for SWBA/fatal/TX-status events. Dependencies/integration: tied to `htc.h`, `struct wmi` from `wmi.h`, ath9k_htc work items, SKB queues, completions, and tasklets. Risks/study notes: sequencing is single-command-at-a-time under `op_mutex`; timeout handling resets `last_seq_id`, so stale responses are dropped, and event processing is intentionally deferred until probe initialization completes.
