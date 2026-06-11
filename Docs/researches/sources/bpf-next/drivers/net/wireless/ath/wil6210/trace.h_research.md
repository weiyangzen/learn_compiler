# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/trace.h

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/trace.h`
- Declares the driver’s tracepoint schema for WMI commands/events, logging, pseudo and per-source IRQs, RX descriptors/status, and TX/TX-status events.
- Important event classes: `wil6210_wmi`, `wil6210_log_event`, `wil6210_irq`; concrete events include `wil6210_wmi_cmd`, `wil6210_wmi_event`, `wil6210_irq_pseudo`, `wil6210_irq_{rx,tx,misc,misc_thread}`, `wil6210_rx`, `wil6210_rx_status`, `wil6210_tx`, `wil6210_tx_done`, `wil6210_tx_status`.
- Depends on tracepoint macros plus descriptor/status accessor helpers from `wil6210.h` and `txrx.h`.
- Integration role is observability for hot paths in IRQ, WMI, and packet processing. When tracing is disabled, stub macros collapse these calls to empty inline functions.
- Risks: trace event payload/format is effectively a tooling ABI for anyone consuming these tracepoints; disabled-tracing stubs reduce overhead but can let trace-only field dependencies rot unnoticed.
