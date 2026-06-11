## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_device.c`
- Purpose: Core device lifecycle and low-level resource management for the Radeon DRM driver: probe-time setup, suspend/resume, reset recovery, memory aperture placement, ATOM/COMBIOS BIOS plumbing, writeback, scratch regs, doorbells, and PX/switcheroo handling.
- Important symbols/configuration: `radeon_family_name[]`; PX quirk table `radeon_px_quirk_list`; helpers like `radeon_program_register_sequence()`, `radeon_surface_init()`, `radeon_scratch_*()`, `radeon_doorbell_*()`, `radeon_wb_*()`, `radeon_vram_location()`, `radeon_gtt_location()`, `radeon_card_posted()`, `radeon_boot_test_post_card()`, `radeon_atombios_init()/fini()`, `radeon_device_init()/fini()`, `radeon_suspend_kms()/resume_kms()`, `radeon_gpu_reset()`. Module params consumed here include `radeon_no_wb`, `radeon_vram_limit`, `radeon_gart_size`, `radeon_agpmode`, `radeon_vm_size`, `radeon_vm_block_size`, `radeon_testing`, and `radeon_benchmarking`.
- Dependencies: Heavy use of DRM core, PCI/PM runtime, VGA switcheroo, MMIO access macros (`RREG32`, `WREG32`), BO/GEM helpers, AGP/GART, HPD, DPM/PM, fence/ring code, and ATOM/COMBIOS interpreter hooks. `radeon_device.h` only exports `radeon_device_is_virtual()`, but this file is the practical device orchestration center.
- Integration role: This is the glue between PCI probe and all Radeon submodules. It initializes ASIC function tables, MMIO/doorbell BARs, switcheroo integration, VRAM/GTT layout, runtime PM eligibility, then invokes higher-level `radeon_init()`. Suspend/resume and GPU reset paths re-enter display, PM, ring-test, and BIOS state restoration flows.
- Risks: Many paths are family-gated and side-effect-heavy; small changes can break only specific ASIC generations. Resource unwind is nontrivial, especially around MMIO/doorbell mapping and runtime PM. `radeon_gpu_reset()` intentionally replays saved ring contents; reset failures can leave `needs_reset` set for retry. VRAM/GTT limiting logic silently reduces usable memory.
- Study notes: Read this as the control-plane map for the driver. Track where `rdev->flags`, `rdev->family`, `mc.mc_mask`, `wb.enabled/use_event`, and `switch_power_state` are set, because later files assume these invariants.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_device.h`
- Purpose: Minimal private header for device-wide helpers exported from `radeon_device.c`.
- Important symbols/configuration: Declares only `bool radeon_device_is_virtual(void);`.
- Dependencies: Depends on surrounding Radeon private headers for practical use, but this file itself is intentionally tiny.
- Integration role: Lets other compilation units query “virtualized environment” status without including the large implementation file.
- Risks: Very low complexity; the main risk is that the header exposes almost nothing, so most device internals are coupled through other private headers instead.
- Study notes: This file is mostly a declaration anchor, not a structural definition header.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_display.c`
- Purpose: KMS display pipeline support: LUT/gamma programming, CRTC/pageflip handling, framebuffer creation, PLL computation, mode-config property creation, display connector setup, AFMT audio block setup, scanout position queries, and modeset init/fini.
- Important symbols/configuration: LUT loaders `legacy_crtc_load_lut()`, `avivo_crtc_load_lut()`, `dce4_crtc_load_lut()`, `dce5_crtc_load_lut()`; pageflip path `radeon_crtc_page_flip_target()`, `radeon_flip_work_func()`, `radeon_crtc_handle_flip()/handle_vblank()`; PLL calculators `radeon_compute_pll_avivo()` and `radeon_compute_pll_legacy()`; mode helpers `radeon_modeset_init()/fini()`, `radeon_crtc_scaling_mode_fixup()`, `radeon_get_crtc_scanoutpos()`. Module params used include `radeon_use_pflipirq` and `radeon_disp_priority`.
- Dependencies: DRM CRTC/framebuffer/property helpers, runtime PM, EDID, Radeon connector/encoder objects, ASIC-family macros, MMIO register programming, and Radeon-specific display/ATOM helpers.
- Integration role: This is the display-side counterpart to `radeon_device.c`: after device bring-up, it constructs CRTCs/connectors/encoders, exposes user-facing properties, handles scanout timing and page flips, and provides framebuffer objects for KMS/fbdev paths.
- Risks: Pageflip completion differs by hardware generation and may use IRQs or vblank polling; comments explicitly call out residual races on pre-AVIVO hardware. PLL search code is policy-heavy and family/flag dependent. `radeon_modeset_init()` ignores the return value of `radeon_pm_late_init()` and returns `0` unconditionally, which is worth checking if debugging late-PM failures.
- Study notes: Separate the file mentally into three areas: CRTC/LUT/pageflip flow, clock/PLL math, and display topology/modeset setup. The pageflip state machine hinges on `flip_status`, `flip_work`, vblank refs, and per-CRTC workqueues.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_dp_auxch.c`
- Purpose: Implements native DisplayPort AUX channel transfers for Radeon hardware.
- Important symbols/configuration: `radeon_dp_aux_transfer_native()`; AUX status/error macros `AUX_RX_ERROR_FLAGS`, `AUX_SW_REPLY_GET_BYTE_COUNT`, `BARE_ADDRESS_SIZE`; `aux_offset[]` maps AUX engine instances to register blocks.
- Dependencies: `drm_dp_aux` messaging, Radeon I2C channel object layout (`struct radeon_i2c_chan`), MMIO register access, and NID register definitions from `nid.h`.
- Integration role: Supplies the low-level transaction backend for DP AUX/I2C-over-AUX traffic used by display detection/training code elsewhere.
- Risks: Hard limit of `msg->size <= 16`; polled completion loop can time out after ~1000 short sleeps; engine selection comes from `chan->rec.i2c_id & 0xf`, so invalid channel metadata would misaddress registers. Error handling maps many hardware faults to generic `-EIO`.
- Study notes: The function explicitly switches the GPIO pad into AUX mode, writes the framed request byte-by-byte, polls for `AUX_SW_DONE`, then decodes reply/ACK. Good file for understanding raw AUX HW protocol packing.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.c`
- Purpose: Top-level DRM/PPCI driver entry point: module parameters, PCI probe/remove integration, PM callbacks, IOCTL dispatch, driver registration, and DRM driver metadata.
- Important symbols/configuration: Large module-param surface including `radeon_no_wb`, `radeon_modeset`, `radeon_agpmode`, `radeon_gart_size`, `radeon_dpm`, `radeon_runtime_pm`, `radeon_vm_size`, `radeon_use_pflipirq`, `radeon_auxch`, `radeon_si_support`, `radeon_cik_support`; probe path `radeon_pci_probe()`; PM ops `radeon_pmops_*`; ioctl wrapper `radeon_drm_ioctl()`; driver object `kms_driver`.
- Dependencies: Linux PCI/PM/module APIs, DRM core, GEM/PRIME paths, switcheroo, and device-management helpers such as `devm_drm_dev_alloc()`. It calls into `radeon_driver_load_kms()`/`unload_kms()` implemented elsewhere.
- Integration role: This is the external ABI/control boundary. It decides whether the radeon driver owns a device, exposes IOCTLs and dumb-buffer entry points, and routes system/runtime PM into `radeon_suspend_kms()` and `radeon_resume_kms()`.
- Risks: Support split with amdgpu for SI/CIK hardware is policy-driven and configurable; mis-set module params can disable support entirely. Runtime PM is PX-only and explicitly forbids non-PX devices. Failure unwind in probe is shallow: after `radeon_driver_load_kms()` failure it only disables the PCI device.
- Study notes: Use this file to map module parameters to behavior in other files. The KMS version history comments also show the user-visible ioctl/ABI evolution and where compatibility constraints likely come from.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_drv.h`
- Purpose: Driver-wide private declarations and legacy/KMS interface version constants.
- Important symbols/configuration: Driver identity macros `DRIVER_NAME`, `DRIVER_DESC`, `DRIVER_AUTHOR`; legacy interface version `DRIVER_MAJOR/MINOR/PATCHLEVEL`; prototypes for KMS load/open/postclose and `radeon_drm_ioctl()`; ATPX handler declarations with `CONFIG_VGA_SWITCHEROO` stubs.
- Dependencies: Includes `radeon_family.h`, firmware/platform headers, and relies on external implementations in `radeon_drv.c` and other files.
- Integration role: Common header for driver registration and ATPX/switcheroo cross-file coordination.
- Risks: The long historical comment block is documentation, but it signals real ABI stability expectations. Conditional ATPX stubs mean callers can compile regardless of switcheroo support.
- Study notes: This header is mostly interface surface; the real operational logic is in `radeon_drv.c` and `radeon_device.c`.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_encoders.c`
- Purpose: Encoder/connector topology helpers, clone mask computation, backlight setup, active-device tracking, panel timing fixups, and digital/dual-link capability decisions.
- Important symbols/configuration: `radeon_setup_encoder_clones()`, `radeon_get_encoder_enum()`, `radeon_link_encoder_connector()`, `radeon_encoder_set_active_device()`, `radeon_get_connector_for_encoder*()`, `radeon_get_external_encoder()`, `radeon_panel_mode_fixup()`, `radeon_dig_monitor_is_duallink()`, `radeon_encoder_is_digital()`. Module param consumed: `radeon_backlight`.
- Dependencies: DRM connector/encoder lists, EDID/display-info fields, ACPI video backlight registration, ATOM/legacy backlight helpers, and Radeon connector/encoder private structs.
- Integration role: Bridges BIOS-derived connector/device bitmasks into DRM object relationships and runtime decisions about which encoder is active, whether native/GPU backlight should exist, and whether digital links need dual-link handling.
- Risks: Logic is highly table/quirk driven by `devices` bitmasks and family checks. Backlight policy mixes module-param override, device quirk, platform guard, and BIOS type; failures may silently fall back to ACPI video.
- Study notes: Track the distinction between `devices`, `active_device`, and connector `devices`. Many later display decisions depend on this mapping being correct.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_family.h`
- Purpose: Canonical enumeration of Radeon ASIC families and driver flag bits shared across KMS/non-KMS code.
- Important symbols/configuration: `enum radeon_family` from `CHIP_R100` through `CHIP_MULLINS`; `enum radeon_chip_flags` including `RADEON_FAMILY_MASK`, mobility/IGP/AGP/PCIe/PX flags.
- Dependencies: None beyond standard C headers included elsewhere.
- Integration role: Core taxonomy header. Probe tables encode `driver_data` using these enums/flags, and many source files branch on `rdev->family` or `rdev->flags`.
- Risks: Ordering is semantically important because many comparisons use `>= CHIP_*` ranges. Reordering would break generation tests throughout the driver.
- Study notes: This file is foundational for understanding all family-gated logic. Memorize the rough breakpoints: pre-R600, R600+, Evergreen/NI, SI, CIK.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_fbdev.c`
- Purpose: fbdev emulation layer on top of DRM/KMS, including pinned VRAM fb allocation, fb_info lifecycle, and runtime PM hooks for fb open/release.
- Important symbols/configuration: `radeon_fbdev_create_pinned_object()`, `radeon_fbdev_destroy_pinned_object()`, `radeon_fbdev_driver_fbdev_probe()`, `radeon_fbdev_fb_open()/release()/destroy()`, `radeon_fbdev_fb_ops`.
- Dependencies: DRM fb-helper APIs, GEM framebuffer helpers, Radeon BO pin/kmap/tiling helpers, runtime PM, and scanout alignment from `radeon_align_pitch()`.
- Integration role: Provides the boot console / legacy fbdev compatibility surface after KMS init. It allocates a scanout-capable pinned BO, wraps it in a DRM framebuffer, and exposes it via `fb_info`.
- Risks: BO is forced into VRAM and pinned, so this consumes precious pinned VRAM. The `fb_tiled` path is compiled but hardcoded `false`, suggesting limited/no tiled fbcon use here. Open path treats `-EACCES` from runtime PM specially.
- Study notes: Useful for following how a BO becomes an actual console framebuffer: allocate BO, pin/kmap it, initialize `drm_framebuffer`, fill `fb_info`, then expose MMIO-visible aperture offsets.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_fence.c`
- Purpose: GPU fence implementation for synchronization, signaling, wait paths, lockup detection, debugfs reporting, and reset triggering.
- Important symbols/configuration: core helpers `radeon_fence_write()/read()`, `radeon_fence_emit()`, `radeon_fence_process()`, `radeon_fence_wait_*()`, `radeon_fence_need_sync()/note_sync()`, `radeon_fence_driver_start_ring()/init()/fini()`, `radeon_fence_driver_force_completion()`. Exposes `dma_fence_ops` as `radeon_fence_ops`.
- Dependencies: DMA-fence framework, per-ring IRQ support, writeback/scratch register infrastructure, delayed workqueues, waitqueues, lockup checks via `radeon_ring_is_lockup()`, and debugfs.
- Integration role: Central GPU/CPU synchronization layer. Rings emit fences into writeback or scratch registers, waiters sleep on `fence_queue`, lockup checks advance signaled seqno or mark `rdev->needs_reset`, and reset paths consume that state.
- Risks: Concurrency is subtle: `exclusive_lock`, `fence_queue.lock`, IRQ refcounts, and delayed work interact. `-EDEADLK` is overloaded as “GPU reset needed”. Fence sequence wrap handling is manual and carefully commented; changes here are high-risk.
- Study notes: Understand three state values per ring: emitted `sync_seq[ring]`, observed `last_seq`, and optional cross-ring `sync_seq[other]`. The file also shows how reset pressure propagates into ordinary waiters.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_gart.c`
- Purpose: Common internal GART table allocation/pinning and page binding management.
- Important symbols/configuration: system-RAM table path `radeon_gart_table_ram_alloc()/free()`, VRAM table path `radeon_gart_table_vram_alloc()/pin()/unpin()/free()`, mapping ops `radeon_gart_bind()/unbind()`, lifecycle `radeon_gart_init()/fini()`.
- Dependencies: PCI DMA APIs, BO management for VRAM-backed tables, dummy page support from `radeon_device.c`, architecture-specific cache-attribute changes on x86, and ASIC-specific callbacks like `radeon_gart_set_page()` and `radeon_gart_tlb_flush()`.
- Integration role: Implements the software-maintained page table backing GPU GTT apertures, independent of exact ASIC programming details. Other code chooses table placement; this file manages the contents and shadow arrays.
- Risks: Assumes `PAGE_SIZE >= RADEON_GPU_PAGE_SIZE`; binding/unbinding writes both shadow `pages_entry[]` and live HW table if mapped. If the VRAM table is not mapped (`gart.ptr == NULL`), updates are deferred and replayed on next pin.
- Study notes: Distinguish CPU pages (`num_cpu_pages`) from GPU pages (`num_gpu_pages`); one CPU page may cover multiple GPU-page entries. The dummy page is the default fill value for unbound slots.

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_gem.c`
- Purpose: GEM/TTM object lifecycle, mmap fault handling, dumb buffers, userptr, tiling/domain ioctls, GEM info/busy/wait operations, and VM address-space mapping ioctls.
- Important symbols/configuration: `radeon_gem_object_create()`, `radeon_gem_fault()`, object funcs `radeon_gem_object_funcs`, IOCTL handlers `radeon_gem_info/create/userptr/set_domain/mmap/busy/wait_idle/set_tiling/get_tiling/va/op`, helpers `radeon_align_pitch()` and `radeon_mode_dumb_create()`.
- Dependencies: DRM GEM + GEM-TTM helpers, TTM BO validation and mmap, DMA-resv, Radeon VM/BO helpers, MMU notifier registration for userptr, PRIME export hooks, and `exclusive_lock`/`pm.mclk_lock`.
- Integration role: This is the main user-facing memory-management API behind Radeon KMS ioctls. It allocates BOs, exposes handles/mmap offsets, tracks objects in `rdev->gem.objects`, and connects per-file VMs to BO virtual addresses on newer hardware.
- Risks: Userptr path is heavily constrained and rejects unsafe flag combinations. Some failures are translated through `radeon_gem_handle_lockup()` into reset attempts. `radeon_gem_busy_ioctl()` dereferences `robj->tbo.resource` via `READ_ONCE`; if debugging crashes, resource lifetime assumptions are worth checking.
- Study notes: Separate “BO creation/placement” from “per-file VM mapping”. The VM side only activates for Cayman+ with working acceleration; that gate explains why older hardware can ignore VA open/close logic entirely.
