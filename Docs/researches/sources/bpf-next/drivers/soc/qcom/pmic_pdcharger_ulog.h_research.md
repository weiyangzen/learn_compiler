# Research: sources/bpf-next/drivers/soc/qcom/pmic_pdcharger_ulog.h

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pmic_pdcharger_ulog.h`
- Tracepoint definition header for charger-PD ULOG lines. It creates a single event, `pmic_pdcharger_ulog_msg`, carrying one string payload.
- Important symbols: `TRACE_SYSTEM pmic_pdcharger_ulog`, `TRACE_EVENT(pmic_pdcharger_ulog_msg, ...)`, and the standard `TRACE_INCLUDE_PATH/FILE` footer required by `define_trace.h`.
- Dependencies/integration: consumed by `pmic_pdcharger_ulog.c`, which calls `trace_pmic_pdcharger_ulog_msg(token)` for each parsed log line. Tooling can then capture logs via ftrace/tracefs rather than printk.
- ABI relevance: trace event field naming and format string are the externally visible tracing contract.
- Study note: this file is intentionally minimal; all message parsing and transport logic live in the `.c` file.
