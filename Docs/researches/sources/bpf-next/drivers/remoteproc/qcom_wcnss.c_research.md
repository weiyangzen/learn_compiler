# Research: sources/bpf-next/drivers/remoteproc/qcom_wcnss.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss.c`
- Purpose: Older Qualcomm WCNSS wireless subsystem PIL driver, separate from the Q6V5 helper path and tightly coupled to the Iris RF companion.
- Important symbols/configuration: `struct wcnss_data` encodes PMU/spare register offsets plus PD and regulator requirements for Riva/Pronto variants. `struct qcom_wcnss` stores PMU/spare MMIO, optional stop-state SMEM bit, PDs/regulators, IRQs, carveout, Iris handle, and sysmon/SMD subdevices. `wcnss_start()` enables PDs and regulators, powers Iris, toggles PMU bits via `wcnss_configure_iris()`, then calls `qcom_scm_pas_auth_and_reset(WCNSS_PAS_ID)`. `wcnss_stop()` optionally asserts a stop bit and waits for `stop_done`, then shuts PAS down.
- Dependencies: SCM PAS APIs, MDT loader, PM domains/runtime PM, regulator bulk API, Qualcomm Iris child driver, sysmon and SMD subdevices, SMEM crash-string access.
- Integration role: Platform driver for legacy WCNSS targets (`riva`, `pronto-v1/v2/v3`) exposing a remoteproc instance with PAS-backed loading but custom bring-up logic.
- Risks and study notes: Unlike the Q6V5 helpers, resource release after successful start is immediate at the end of `wcnss_start()` after ready/boot wait, because the handover IRQ is documented as firing too early. That timing quirk is central to understanding failures. Probe/remove cleanup also relies on optional IRQ presence and old-device-tree fallback from power domains to regulators.
