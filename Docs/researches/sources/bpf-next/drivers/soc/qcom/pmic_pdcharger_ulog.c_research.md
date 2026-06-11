# Research: sources/bpf-next/drivers/soc/qcom/pmic_pdcharger_ulog.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pmic_pdcharger_ulog.c`
- Debug-only RPMsg driver that periodically requests charger-PD ULOG text from remote firmware and emits each newline-delimited line through a tracepoint.
- Important symbols: `pmic_pdcharger_ulog_request()`, `pmic_pdcharger_ulog_work()`, `pmic_pdcharger_ulog_handle_message()`, and `pmic_pdcharger_ulog_rpmsg_callback()`. Message format is fixed around `GET_CHG_ULOG_REQ` and a large inline response buffer.
- Dependencies/integration: RPMsg plus the local tracepoint declared in `pmic_pdcharger_ulog.h`. The module intentionally omits `MODULE_DEVICE_TABLE`, so it is meant for manual loading rather than normal auto-probe.
- Behavior is pull-based: probe sends an initial request, a received response is parsed and then schedules the next delayed request after `LOG_DEFAULT_TIME_MS`.
- Risks/study notes: the response parser requires `len == sizeof(struct get_ulog_resp_msg)`, so shorter valid payloads are rejected. Logging cadence depends on getting responses; if the remote side stops replying, polling stops. `SET_CHG_ULOG_PROP_REQ` is defined but unused in the visible code.
