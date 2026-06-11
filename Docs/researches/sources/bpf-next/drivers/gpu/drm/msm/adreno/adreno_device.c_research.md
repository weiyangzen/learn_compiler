# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_device.c

Source group: `group-001711-83a89abf67a3`
Grouped report: `Docs/researches/groups/group-001711-83a89abf67a3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_device.c`
- Purpose: common Adreno platform-driver entrypoint, chip identification, module parameters, firmware/load sequencing, and PM/component glue.
- Important symbols:
  - Module params: `hang_debug`, `snapshot_debugbus`, `enable_preemption`, `disable_acd`, `skip_gpu`.
  - `adreno_info()`: chip ID lookup across generation gpulists.
  - `adreno_load_gpu()`: firmware load, optional ucode load, runtime PM enable, first HW init, debugfs hookup.
  - `find_chipid()`: DT parsing from `compatible` or legacy `qcom,chipid`.
  - `adreno_has_gpu`, `adreno_bind`, `adreno_unbind`, `adreno_probe`, `adreno_remove`, `adreno_shutdown`.
  - `adreno_runtime_suspend` / `resume`, `adreno_system_suspend` / `resume`, scheduler parking helpers.
- Dependencies: component framework, runtime/system PM, DT helpers, generation-specific gpulists and init callbacks.
- Integration role: this is the top-level bridge from platform device discovery to a concrete `msm_gpu` instance and its lifecycle.
- Risks:
  - `config` in `adreno_bind()` is a `static struct adreno_platform_config`; that is shared mutable state across binds.
  - `find_chipid()` reads only the first `compatible` string for the modern path.
  - `skip_gpu` suppresses registration entirely and can make the driver appear absent by configuration alone.
- Study notes: this file explains control flow better than hardware details. Read it to understand when generation-specific code runs and how suspend avoids racing the DRM scheduler.
