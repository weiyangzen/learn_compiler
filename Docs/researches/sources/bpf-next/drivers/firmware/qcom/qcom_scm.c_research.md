# Research: sources/bpf-next/drivers/firmware/qcom/qcom_scm.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qcom/qcom_scm.c`
- Purpose: main Qualcomm SCM driver and exported API surface for boot, PAS, memory assignment, crypto/ICE, QSEECOM, QTEE, waitqueues, download mode, and platform-device bring-up.
- Important symbols: global `__scm`, convention probe `__get_convention()`, top-level dispatchers `qcom_scm_call()` / `_atomic()`, huge family of exported APIs (`qcom_scm_pas_*`, `qcom_scm_assign_mem`, `qcom_scm_ice_*`, `qcom_scm_qseecom_*`, `qcom_scm_qtee_*`, etc.), `qcom_scm_probe()`.
- Dependencies/integration: depends on clocks, interconnect, reserved memory, `qcom_tzmem`, reset-controller framework, OF IRQ plumbing, SMCCC transport backends, and optionally QSEECOM/QTEE/Gunyah watchdog child devices.
- Behavior: probe enables TZMem, creates a mempool, discovers waitqueue support/IRQ, publishes `__scm` with release/acquire ordering, then initializes optional subsystems. Runtime APIs wrap secure calls with the needed clock/bandwidth votes and buffer preparation.
- QSEECOM path: includes serialized non-reentrant SCM calls, version probing, machine allowlist, platform-device creation, app ID lookup, and app send support.
- Risks: this file is highly stateful and central. Many APIs assume `__scm` is initialized; some branches silently degrade by availability probing. Security-sensitive paths manipulate raw physical addresses, memory ownership, wrapped keys, or boot/shutdown state. The allowlist comment explicitly admits incomplete QSEECOM reentrancy support.
- Study notes: read in layers: probe/setup first, then `qcom_scm_call*`, then one API family at a time. The PAS and QSEECOM sections are especially ABI-heavy.
