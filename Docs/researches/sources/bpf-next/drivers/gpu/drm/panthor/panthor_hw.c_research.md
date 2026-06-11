# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.c`
- Purpose: hardware-generation binding and GPU identity discovery layer.
- Important symbols: `panthor_hw_match[]` maps GPU architecture-major ranges to `panthor_hw` ops tables (`v10` uses GPU-block reset/L2 ops; `v14` switches to power-controller ops); `panthor_hw_info_init()` fills `ptdev->gpu_info` from registers and logs model/features; `get_gpu_model_name()` derives marketing names from GPU ID, shader count, and ray-intersection capability; `panthor_hw_power_status_register/unregister()` toggle power IRQ tracing across all bound devices.
- Dependencies/integration: sits between raw registers and higher-level device init; depends on `panthor_gpu`, `panthor_pwr`, register macros, and optional `nvmem` override of `shader_present`.
- Risks/study notes: architecture support is explicit and bounded; unsupported `gpu_id` majors fail binding with `-EOPNOTSUPP`; some model-name selection is heuristic on shader-count thresholds, not just product ID.
