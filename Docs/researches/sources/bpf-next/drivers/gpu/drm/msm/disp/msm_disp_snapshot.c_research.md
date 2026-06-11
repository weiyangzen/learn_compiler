# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.c`
- Purpose: asynchronous display-state snapshot trigger and devcoredump publication path.
- Important symbols: `msm_disp_snapshot_state_sync()` allocates `msm_disp_state`, records device pointers, initializes block list, and delegates capture; `_msm_disp_snapshot_work()` serializes capture under `kms->dump_mutex`, optionally logs to console, then publishes a coredump with `dev_coredumpm`; `msm_disp_snapshot_init/destroy()` manage worker and mutex.
- Dependencies: `msm_kms`, kthread worker API, DRM coredump printer, devcoredump framework, snapshot utility functions declared in the companion header.
- Integration role: infrastructure for post-failure diagnostics across display subsystems.
- Risks: `msm_disp_snapshot_init()` logs worker-creation failure but still initializes `dump_work`; callers must ensure they do not queue work on an error pointer later; read callback is `__maybe_unused`, so behavior depends on coredump config.
- Study notes: state capture is intentionally serialized independently of IRQ context and display operation by a dedicated worker plus `dump_mutex`.
