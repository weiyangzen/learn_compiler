## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_i2c.c`
- Purpose: Radeon display-side I2C/DDC transport layer. It probes EDID (`radeon_ddc_probe`), exposes per-connector buses (`radeon_i2c_create/init/add/lookup`), implements GPIO bit-banging, and selects DDC/clock-data mux ports on routed boards.
- Important symbols/configuration: `pre_xfer`/`post_xfer` switch GPIO pads into software I2C mode; `r100_hw_i2c_xfer` and `r500_hw_i2c_xfer` drive ASIC-specific hardware engines; `radeon_hw_i2c_xfer` dispatches by `rdev->family`; adapter choice depends on `rec->mm_i2c`, `rec->hw_capable`, global `radeon_hw_i2c`, and `ASIC_IS_DCE3`.
- Dependencies/integration/risk notes: heavily tied to register macros (`RREG32/WREG32`), `radeon_i2c_bus_rec`, DRM EDID helpers, and Atom/ComBIOS init paths. Many families are explicitly unsupported or marked `/* todo */`; transfer loops are polling/timeout based; router programming writes fixed device registers (`0x1`, `0x3`), so misdescribed mux metadata can silently break detection.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ib.c`
- Purpose: GPU indirect buffer lifecycle management: allocate suballocated IB memory, schedule IBs on rings, and maintain the shared IB pool.
- Important symbols/configuration: `radeon_ib_get` allocates from `rdev->ring_tmp_bo`; VM-backed IBs use `RADEON_VA_IB_OFFSET`; `radeon_ib_schedule` locks the ring, syncs fences/VM state, optionally emits a SI-era `const_ib`, then emits a fence; `radeon_ib_pool_init/fini` own the `radeon_sa_manager`.
- Dependencies/integration/risk notes: depends on ring, fence, sync, VM, and suballocator APIs (`radeon_ring_*`, `radeon_sync_*`, `radeon_vm_*`, `radeon_sa_bo_*`). Pool memory policy changes at `CHIP_BONAIRE` (WC GTT vs cacheable GTT earlier). Failure on GFX ring test in `radeon_ib_ring_tests` disables acceleration globally; other ring failures degrade features but continue.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_irq_kms.c`
- Purpose: KMS interrupt install/uninstall and shared interrupt state management for hotplug, DP work, vblank/pageflip/software-ring interrupts, and HDMI audio format interrupts.
- Important symbols/configuration: `radeon_driver_irq_handler_kms` delegates to per-ASIC `radeon_irq_process`; `radeon_irq_kms_init` initializes vblank, optional MSI, and work items; `radeon_irq_kms_*_get/put` refcount interrupt sources via atomics; `radeon_irq_kms_set_irq_n_enabled` is the low-level enable/disable helper.
- Dependencies/integration/risk notes: integrates DRM vblank, runtime PM, PCI/MSI, hotplug helpers, and per-ASIC `radeon_irq_set/process`. `radeon_msi_ok` contains platform quirks and hard-coded subsystem IDs. Correctness depends on atomic counters plus `irq.lock`; missing paired put/disable calls would leave interrupts enabled.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.c`
- Purpose: Main DRM/KMS driver glue for device load/unload, open/close, user info ioctl handling, runtime PM setup, VM-per-file setup on Cayman+, and KMS vblank callbacks.
- Important symbols/configuration: `radeon_driver_load_kms` derives bus/PX flags, runs `radeon_device_init` then `radeon_modeset_init`, and enables runtime PM for PX systems; `radeon_info_ioctl` multiplexes many ABI queries from `drm_radeon_info`; `radeon_driver_open_kms/postclose_kms` allocate/free `struct radeon_fpriv` and map/unmap the shared IB pool into per-file VM.
- Dependencies/integration/risk notes: depends on PCI capability probing, ACPI/ATPX, runtime PM, TTM resource managers, command rings, VM, UVD/VCE handle tracking, and many `rdev->config.*` layouts keyed by family. ABI behavior is very family-sensitive and sometimes intentionally quirky (`RADEON_INFO_ACCEL_WORKING` lies for evergreen); several branches trust user-provided request payloads after `copy_from_user`, so request-code stability matters.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.h`
- Purpose: tiny private header exporting KMS vblank entry points.
- Important symbols/configuration: declares `radeon_get_vblank_counter_kms`, `radeon_enable_vblank_kms`, and `radeon_disable_vblank_kms`.
- Dependencies/integration/risk notes: this is a narrow boundary between generic DRM KMS code and Radeon-specific vblank implementation; no local policy beyond the include guard.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_crtc.c`
- Purpose: legacy pre-Atom CRTC programming path: timing registers, PLL programming, framebuffer base/pitch programming, RMX scaling/centering, DPMS, and helper hooks.
- Important symbols/configuration: `radeon_crtc_do_set_base` pins scanout BOs in VRAM and computes tiled/linear offsets; `radeon_set_crtc_timing` and `radeon_set_pll` program legacy display and PLL registers, with TV/LVDS special cases; `radeon_legacy_rmx_mode_set` implements `RMX_FULL/CENTER/ASPECT/OFF`; helper table `legacy_helper_funcs` wires into DRM modeset.
- Dependencies/integration/risk notes: deeply register-level and family-conditional (`R300`, `RS4xx`, mobility, single-vs-dual CRTC). It depends on framebuffer format metadata, BO pinning, TV helpers, encoder state, and PM clock recomputation. Risks are mostly hardware corner cases: 27-bit legacy scanout address limit, tiling-mode-specific address math, PLL lock workarounds, and comments documenting known wedges if CRTCs are reprogrammed independently.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.c`
- Purpose: legacy encoder implementations for LVDS, internal/external TMDS, primary DAC, TV DAC, backlight support, mode detection, and encoder object creation.
- Important symbols/configuration: each encoder class has DRM helper callbacks for `dpms/prepare/mode_set/commit/detect/disable`; `radeon_legacy_backlight_init` registers a native backlight device and infers polarity heuristically; `radeon_add_legacy_encoder` maps BIOS/ATOM encoder IDs to concrete DRM encoders and private data.
- Dependencies/integration/risk notes: depends on `radeon_mode.h` structures, BIOS-specific data sources (AtomBIOS vs ComBIOS), backlight, ACPI video policy, and external TMDS/I2C helpers. Detection paths are invasive register pokes with delays and hardware-generated load sensing; several OEM/mac/ASIC quirks are hard-coded, so this is a high-regression area when touching register sequencing.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.h`
- Purpose: small header exposing legacy encoder construction and backlight initialization APIs.
- Important symbols/configuration: `radeon_legacy_backlight_init` and `radeon_add_legacy_encoder`.
- Dependencies/integration/risk notes: acts as a narrow declaration surface for the larger legacy encoder implementation; no policy or data types are introduced here.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_tv.c`
- Purpose: integrated analog TV-out timing/programming support, including standard-specific timing tables, restart computation, PLL programming, scaler/filter setup, and CRTC/PLL adjustments for TV mode.
- Important symbols/configuration: `available_tv_modes` encodes canned PAL/NTSC timing/PLL constants; `radeon_legacy_tv_mode_set` programs the whole TV pipeline; `radeon_legacy_tv_init_restarts` derives horizontal/vertical/frame restart positions from user-adjustable `h_pos/v_pos/h_size`; `radeon_legacy_tv_adjust_crtc_reg/pll1/pll2` override generic CRTC/PLL programming for TV routing.
- Dependencies/integration/risk notes: tightly coupled to `struct radeon_encoder_tv_dac`, TV-related register fields, and the legacy CRTC/encoder paths. Many values are literal analog-tuning constants and FIFO table writes; correctness depends on exact sequencing, PLL lock polling, and standard selection from encoder state, so this code is hard to validate without hardware.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_mn.c`
- Purpose: MMU interval notifier support for userptr-backed Radeon BOs so GPU mappings are invalidated when CPU page tables change.
- Important symbols/configuration: `radeon_mn_register` installs `mmu_interval_notifier` over the BO size; `radeon_mn_invalidate` reserves the BO, waits for outstanding use, moves placement to `RADEON_GEM_DOMAIN_CPU`, and revalidates; `radeon_mn_unregister` removes the notifier.
- Dependencies/integration/risk notes: depends on Linux MMU notifier APIs, TTM placement/validation, and BO reservation/fencing. The in-file FIXME is important: the driver appears to rely on `get_user_pages` without a fully safe `mmu_interval_read_begin` pattern around PTE reads, so userptr synchronization remains a known correctness risk.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_mode.h`
- Purpose: central display/modesetting private header defining Radeon display data structures, enums, constants, and function prototypes spanning connectors, encoders, CRTCs, I2C, TV, DP, PLLs, backlight, and BIOS helpers.
- Important symbols/configuration: key structs include `radeon_i2c_bus_rec`, `radeon_i2c_chan`, `radeon_mode_info`, `radeon_crtc`, `radeon_encoder`, `radeon_connector`, and legacy encoder-private structs; enums cover RMX, TV standards, HPD pins, underscan, audio, dithering, connector tables; `RADEON_MAX_*` constants size arrays and IRQ/display resources.
- Dependencies/integration/risk notes: this file is the type-level map for the whole display stack and exposes many family/firmware crossovers (AtomBIOS, ComBIOS, DP AUX, TV, backlight, scanout). Changes here have high blast radius because function prototypes and structure layouts are shared broadly across DRM Radeon code.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.c`
- Purpose: Radeon GEM/TTM buffer-object implementation: creation/destruction, placement policy, pin/unpin, CPU mapping, tiling/surface-register management, VRAM eviction, move notification, page-fault handling, BO-list validation for submissions, and fence attachment.
- Important symbols/configuration: `radeon_bo_create` selects TTM type and placement while sanitizing WC/UC flags per bus/architecture/family quirks; `radeon_ttm_placement_from_domain` builds placement arrays from Radeon domains; `radeon_bo_pin_restricted` enforces visible-VRAM/max-offset constraints; `radeon_bo_list_validate` performs command-submission placement with a dynamic “bytes moved” threshold; `radeon_bo_get_surface_reg/check_tiling` manage hardware surface registers for tiled VRAM BOs.
- Dependencies/integration/risk notes: integrates deeply with TTM, DRM GEM/prime, DMA-resv fencing, VM invalidation, and ASIC-specific surface registers. Notable risks are platform-specific cacheability restrictions, visible-VRAM constraints during faults, prime-shared BO migration rules, and heuristics that trade placement optimality for submission-time stability under VRAM pressure.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_object.h`
- Purpose: BO helper header exposing Radeon domain/offset helpers, reservation wrappers, BO API declarations, and suballocator helpers.
- Important symbols/configuration: inline helpers map TTM mem types to Radeon domains (`radeon_mem_type_to_domain`), reserve/unreserve BOs, compute GPU offsets/sizes/page counts/mmap offsets, and compute suballocated IB addresses (`radeon_sa_bo_gpu_addr/cpu_addr`).
- Dependencies/integration/risk notes: this is the convenience layer every BO caller uses, so its semantics matter: `radeon_bo_gpu_offset` assumes pinned or reserved BOs, `radeon_bo_reserve` normalizes `-ERESTARTSYS` handling, and the suballocator helpers assume `drm_suballoc` is backed by `struct radeon_sa_manager`.
