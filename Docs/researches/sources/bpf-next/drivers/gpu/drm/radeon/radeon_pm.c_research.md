# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_pm.c

Source group: `group-001791-72c1032e78a0`
Grouped report: `Docs/researches/groups/group-001791-72c1032e78a0_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_pm.c`
Purpose: core Radeon power-management implementation, spanning legacy profile/dynpm paths and newer DPM path. It owns state selection, clock transitions, suspend/resume hooks, sysfs/debugfs/hwmon exposure, and thermal/UVD/VCE-triggered policy changes.

Important symbols/configuration:
- Timing constants: `RADEON_IDLE_LOOP_MS`, `RADEON_RECLOCK_DELAY_MS`, `RADEON_WAIT_VBLANK_TIMEOUT`.
- Mode split: `PM_METHOD_PROFILE`, `PM_METHOD_DYNPM`, `PM_METHOD_DPM` drive almost every branch.
- Legacy path centers on `radeon_pm_update_profile()`, `radeon_set_power_state()`, `radeon_pm_set_clocks()`, `radeon_pm_compute_clocks_old()`.
- DPM path centers on `radeon_dpm_pick_power_state()`, `radeon_dpm_change_power_state_locked()`, `radeon_pm_compute_clocks_dpm()`, `radeon_pm_init_dpm()`.
- User/kernel interfaces: sysfs attrs `power_profile`, `power_method`, `power_dpm_state`, `power_dpm_force_performance_level`; hwmon attrs for temperature, fan PWM, sclk, vddc; debugfs file `radeon_pm_info`.
- Quirk gating: `radeon_dpm_quirk_list` disables DPM on known-problem boards.

Dependencies:
- Linux subsystems: `power_supply`, `hwmon`, `debugfs`, workqueues, wait queues, mutex/rwsem primitives.
- DRM/display: CRTC iteration, vblank refs, scanout position, bandwidth/watermark updates.
- Radeon internals: ASIC callback tables (`rdev->asic->pm` / `rdev->asic->dpm`), fences/rings, AtomBIOS power tables, thermal helpers, UVD/VCE/DPM helpers.

Integration role:
- Sits between policy inputs (AC power, active CRTCs, thermal state, video blocks, user sysfs choices) and hardware programming callbacks.
- Synchronizes reclocking with idle/vblank/ring drain requirements to reduce glitches.
- Exposes observable/control surfaces for userspace while keeping most PM logic private to the driver.

Risks:
- Locking is subtle: code mixes `pm.mutex`, `mclk_lock`, `ring_lock`, delayed work, and vblank waits; ordering mistakes elsewhere would deadlock easily.
- Sysfs parsers use `strncmp(..., strlen(token))`, so prefix matches are accepted (`"highXYZ"` matches `"high"`), which is permissive but not strict.
- Many operations are best-effort: some failures just abort a transition or disable DPM, leaving fallback/default clocks.
- Hardware behavior is heavily callback-dependent; unsupported or partially implemented ASIC hooks change visibility and semantics at runtime.
- Legacy and DPM codepaths duplicate recovery/default-clock logic, increasing maintenance drift risk.

Study notes:
- Read this as two implementations sharing one façade: “old” PM versus DPM.
- Follow state flow through `radeon_pm_compute_clocks()` first; it is the main recomputation entrypoint.
- For transition safety, trace `radeon_pm_set_clocks()` and `radeon_dpm_change_power_state_locked()` side by side.
- The hwmon visibility callback is useful for understanding which features are mandatory versus optional per ASIC.
