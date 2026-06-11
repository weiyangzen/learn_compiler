# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_agp.c

Source group: `group-001786-7bb0e7b8049b`
Grouped report: `Docs/researches/groups/group-001786-7bb0e7b8049b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_agp.c`
Purpose: AGP transport setup and lifecycle for Radeon devices when `CONFIG_AGP` is enabled. It initializes AGP bridge state, queries capabilities, applies hardware-specific speed quirks, enables the selected AGP mode, and wires AGP aperture values into the device memory controller/GTT fields.

Important symbols/configuration: `struct radeon_agpmode_quirk` and `radeon_agpmode_quirk_list[]` encode exact host bridge + GPU + subsystem matches that force safer AGP rates. The helper chain is `radeon_agp_head_init()` -> `radeon_agp_head_acquire()` -> `radeon_agp_head_info()` -> `radeon_agp_head_enable()`. The main policy function is `radeon_agp_init()`, which computes `default_mode` from `RADEON_AGP_STATUS`/`RADEON_AGPv3_MODE`, validates the module/global override `radeon_agpmode`, disables fast writes via `mode.mode &= ~RADEON_AGP_FW_MODE`, and then programs `rdev->mc.agp_base`, `gtt_size`, `gtt_start`, and `gtt_end`. Resume/suspend are thin wrappers around init/fini.

Dependencies: Linux PCI and AGP backend helpers (`agp_find_bridge`, `agp_backend_acquire`, `agp_enable`, `agp_copy_info`), DRM core types, and Radeon-local register macros/types from `radeon.h` such as `RREG32`, `WREG32`, family IDs, and AGP mode bit definitions.

Integration role: this is the transport-specific path for older AGP hardware. Its output feeds the generic memory-management side by establishing the GTT aperture and by leaving `rdev->agp` in an acquired/enabled state for later use.

Risks: `radeon_agpmode` is mutated in place, so validation/defaulting has global side effects beyond the current call. Quirk matching is strict and table-driven; unsupported bad combinations fall back to generic logic and may remain unstable. For families above `CHIP_RV350`, the code trusts host-provided mode bits because those chips may not expose `RADEON_AGP_STATUS`, so misconfigured platform firmware cannot be cross-checked here. AGP is hard-disabled for apertures under 32 MiB.

Study notes: the distinction between AGP transport and the GART implementation matters. This file only negotiates/activates AGP and populates aperture-derived MC fields; fallback away from AGP is handled elsewhere, notably by `radeon_agp_disable()` in `radeon_asic.c`.
