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

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_pm.h`
Purpose: minimal private header exposing the PM ACPI entrypoint to the rest of the Radeon driver.

Important symbols/configuration:
- Declares only `void radeon_pm_acpi_event_handler(struct radeon_device *rdev);`.

Dependencies:
- Relies on `struct radeon_device` being visible from including translation units.

Integration role:
- Keeps the public surface of `radeon_pm.c` narrow; most PM internals stay file-local.

Risks:
- The header is intentionally sparse, so other PM entrypoints must be declared elsewhere or remain local; this limits accidental coupling but can make call-site discovery less obvious.

Study notes:
- This file signals that AC power/battery changes are one explicit cross-module PM trigger.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.c`
Purpose: PRIME/dma-buf interop for Radeon GEM buffer objects. It handles scatter-gather export/import plus pin/unpin helpers for shared buffers.

Important symbols/configuration:
- `radeon_gem_prime_get_sg_table()`: exports TTM pages as an `sg_table`.
- `radeon_gem_prime_import_sg_table()`: wraps an imported dma-buf SG list in a Radeon BO using `RADEON_GEM_DOMAIN_GTT`.
- `radeon_gem_prime_pin()` / `radeon_gem_prime_unpin()`: pin shared BOs into GTT and maintain `prime_shared_count`.
- `radeon_gem_prime_export()`: refuses export of userptr-backed TTM objects via `radeon_ttm_tt_has_userptr()`.

Dependencies:
- DMA-buf/PRIME APIs, TTM page tables, reservation objects (`dma_resv`), Radeon BO creation/pinning, and the driver’s GEM object list.

Integration role:
- Bridges generic DRM PRIME hooks to Radeon-specific BO lifecycle and memory-placement rules.
- Imported BOs are inserted into `rdev->gem.objects`, making them visible to normal GEM/TTM management.

Risks:
- Sharing state is manually tracked with `prime_shared_count`; mismatched pin/unpin or lifetime bugs would be hard to diagnose.
- Import path always creates GTT-backed BOs from foreign memory, so performance/capability differs from native VRAM allocations.
- Export explicitly blocks userptr-backed memory, which is correct defensively but is a behavior boundary callers must expect.

Study notes:
- The key policy decision is “shared PRIME memory lives in GTT.”
- Compare the import path’s `dma_resv_lock()` usage with broader BO creation flows if studying synchronization.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.h`
Purpose: private header declaring Radeon PRIME helper entrypoints.

Important symbols/configuration:
- Declares export/import, SG-table conversion, pin/unpin, and vmap/vunmap helpers:
  `radeon_gem_prime_export`, `radeon_gem_prime_get_sg_table`, `radeon_gem_prime_pin`, `radeon_gem_prime_unpin`, `radeon_gem_prime_vmap`, `radeon_gem_prime_vunmap`, `radeon_gem_prime_import_sg_table`.

Dependencies:
- Depends on DRM GEM, dma-buf attachment, and scatterlist types being available to includers.

Integration role:
- Serves as the internal contract for wiring Radeon into DRM PRIME support.

Risks:
- `vmap`/`vunmap` are declared here but not implemented in the provided `.c`, so their definitions live elsewhere; this header alone is not enough to understand the full PRIME surface.

Study notes:
- The header makes clear that PRIME support spans more than import/export; CPU mappings are part of the contract too.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_reg.h`
Purpose: large register-definition header for Radeon MMIO programming. It provides register offsets, bit masks, packet encodings, and generation-specific constants used across display, PM, memory controller, 2D/3D, CP, TV-out, GPIO/I2C, and PCIe paths.

Important symbols/configuration:
- Pulls in newer generation headers first: `r300_reg.h`, `r500_reg.h`, `r600_reg.h`, `evergreen_reg.h`, `ni_reg.h`, `si_reg.h`, `cik_reg.h`.
- Defines shared packet ABI helpers/macros such as `RADEON_CP_PACKET*`, `RADEON_CP_PACKET_GET_*`, `R100_CP_PACKET0_GET_REG`, `R600_CP_PACKET0_GET_REG`.
- Visible subsystems include display/CRTC timing, PLL/clock control, memory controller, bus/AGP/PCIe, overlay/video capture, 2D/3D engine state, command processor, and TV encoder.
- Many macros encode hardware bitfield semantics directly, making this header part of the driver’s low-level hardware ABI vocabulary.

Dependencies:
- Used by C sources that directly program registers or build command packets.
- Depends on included per-generation register headers for newer ASIC families.

Integration role:
- Centralizes symbolic names for hardware programming, reducing magic numbers across the driver.
- Acts as a compatibility layer across many Radeon generations in one place.

Risks:
- The file itself warns it was converted from `r128_reg.h` and “a full audit” is needed; that is a strong reliability caveat.
- Mixed-generation content and repeated macro names/redefinitions make it easy to use the wrong register/bit for a given ASIC.
- Because these are raw hardware constants, mistakes propagate directly into MMIO writes or command-stream encoding.

Study notes:
- Treat this as a shared hardware dictionary, not a coherent module.
- When tracing a runtime path, search for the specific register family you need rather than reading top-to-bottom.
- Pay attention to generation prefixes (`R200`, `R300`, `R600`, `RS400`, etc.); identical functional areas often have family-specific encodings.
