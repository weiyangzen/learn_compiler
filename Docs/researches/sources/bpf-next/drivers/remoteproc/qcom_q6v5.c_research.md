# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5.c`
- Purpose: Common lifecycle/IRQ helper for Qualcomm Hexagon/Q6 remoteproc drivers. It centralizes boot/shutdown handshakes, crash reporting, interconnect voting, and optional AOSS QMP load-state toggling.
- Important symbols/configuration: `qcom_q6v5_prepare()` raises ICC bandwidth, enables load-state, resets completions, sets `running`, and enables `handover_irq`; `qcom_q6v5_unprepare()` disables handover IRQ, clears load-state, drops ICC vote, and reports whether handover ever happened; `qcom_q6v5_request_stop()` uses SMP2P state bit `stop_bit` and waits on `stop_done`; `qcom_q6v5_panic()` sets the stop bit and returns fixed `Q6V5_PANIC_DELAY_MS`; `qcom_q6v5_init()` wires named IRQs (`wdog`, `fatal`, `ready`, `handover`, `stop-ack`), stop-state SMEM, QMP handle, and ICC path.
- Dependencies: Linux remoteproc core (`rproc_report_crash`), Qualcomm SMEM/SMEM-state APIs, QMP/AOSS messaging, interconnect API, platform IRQ resources. Requires a populated `struct qcom_q6v5` from the header.
- Integration role: Shared building block for ADSP, MSS, PAS, and WCSS loaders. Drivers call `prepare/start/wait_for_start/request_stop/unprepare` around their hardware-specific reset and firmware loading flows.
- Risks and study notes: Cleanup ordering matters: callers are warned not to call `unprepare()` if `wait_for_start()` failed. `handover_irq` is explicitly disabled until boot. Shutdown behavior is split across IRQ-driven stop-ack and watchdog fallback. `q6v5_load_state_toggle()` silently becomes a no-op if no QMP endpoint exists.
