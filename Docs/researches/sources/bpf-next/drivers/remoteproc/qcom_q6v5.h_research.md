# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5.h

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5.h`
- Purpose: Public shared state and API for Qualcomm Q6V5 remoteproc helpers.
- Important symbols/configuration: `struct qcom_q6v5` stores device/rproc handles, SMEM stop state, optional QMP endpoint, ICC path, all relevant IRQ numbers, completions for boot/stop, crash-reason SMEM ID, `running`, `handover_issued`, optional `load_state`, and a handover callback.
- Dependencies: Forward-declares `icc_path`, `rproc`, `qcom_smem_state`, `qcom_sysmon`; includes completions and AOSS QMP definitions.
- Integration role: Embedded by multiple Qualcomm remoteproc implementations so they share the same crash/stop/start signaling model.
- Risks and study notes: The header exposes mutable state directly, so correctness depends on consistent sequencing by callers. `load_state` and `handover` are optional. There is no internal locking contract here; interrupt and caller-side coordination must stay aligned.
