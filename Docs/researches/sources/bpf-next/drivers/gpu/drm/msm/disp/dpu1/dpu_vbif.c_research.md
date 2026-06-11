# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.c`
- Purpose: VBIF programming helpers for OT limit, QoS remap, error clearing, memory type initialization, and debugfs exposure.
- Important symbols: `_dpu_vbif_wait_for_xin_halt()` polls halt status with timeout; `_dpu_vbif_get_ot_limit()` chooses default/dynamic OT limit; `dpu_vbif_set_ot_limit()` applies OT, halts client, waits, then resumes; `dpu_vbif_set_qos_remap()` writes per-priority remap; debugfs exposes catalog-configured OT tables.
- Dependencies/integration: Operates through `dpu_kms->hw_vbif` and the `dpu_hw_vbif` ops table; uses tracepoints `trace_dpu_perf_set_ot` and `trace_dpu_vbif_wait_xin_halt_fail`.
- Risks: `dpu_vbif_set_ot_limit()` writes the limit before halting the client, so correctness depends on HW tolerating that ordering; `_dpu_vbif_get_ot_limit()` returns `-EINVAL` through a `u32` path on invalid args, which becomes a large unsigned value if misused.
- Study notes: Dynamic OT is only applied for WFD (`is_wfd`) and only if the VBIF advertises `DPU_VBIF_QOS_OTLIM`; the OT value is masked to 8 bits before programming.
