# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_trace.h

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_trace.h`
Purpose: trace event definitions for mt76x02 device and TX-status events. Important symbols: `TRACE_SYSTEM mt76x02`, event class `dev_evt`, events `mac_txstat_poll` and `mac_txstat_fetch`, plus helper macros for device naming and WCID/pktid printing. Dependencies/integration: included by MAC code via `trace.h`; generated tracepoints expose driver internals to ftrace/perf. Risks/study notes: event payload structure mirrors `mt76x02_tx_status`; changing it affects trace consumers and debugging workflows.
