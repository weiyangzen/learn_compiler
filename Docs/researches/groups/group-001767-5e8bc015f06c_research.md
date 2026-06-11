## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm69299.c`
- Purpose: DRM MIPI-DSI panel driver for two Visionox RM69299 variants; wires panel power/reset, init command tables, display mode exposure, and optional DCS backlight into `drm_panel`/`mipi_dsi_driver`.
- Important symbols/config: `visionox_rm69299_panel_desc` selects mode/init sequence/brightness policy; large static `*_init_seq` arrays are the panel ABI; `prepare/unprepare` switch DSI LPM around DCS init/sleep/display on/off; probe fixes 4 lanes, `RGB888`, video mode, non-continuous clock, and OF compatibles `visionox,rm69299-1080p-display` / `visionox,rm69299-shift`.
- Dependencies/integration/risks/study: depends on regulators, reset GPIO, MIPI DCS helpers, and OF match data; `prepare_prev_first = true` affects bridge/panel sequencing; risks are table-driven magic values, hard-coded physical size, and direct `mode_flags` toggling around brightness reads/writes.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm692e5.c`
- Purpose: Command-mode Visionox RM692E5 panel driver with DSC-enabled DSI bring-up, multi-refresh mode exposure, and 12-bit backlight handling.
- Important symbols/config: `visionox_rm692e5_on()` is a generated vendor-style DCS script; `ctx->dsc` is configured in probe for DSC 1.1, 540-pixel slices, 10 bpc, 8 bpp; `visionox_rm692e5_prepare()` powers/reset/init panel, then packs PPS via `drm_dsc_pps_payload_pack()` and enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Dependencies/integration/risks/study: depends on DRM DSC helpers, DSI host `dsi->dsc`, regulators/GPIO, and fixed modes at 120/90/60 Hz; `disable` and `unprepare` are split, so sleep/off happens before rails drop; main risks are opaque register script, exact reset delays, and lack of variant data despite a single compatible.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-vtdr6130.c`
- Purpose: Video-mode AMOLED panel driver for Visionox VTDR6130 using a long vendor DCS sequence plus standard DRM panel/backlight hooks.
- Important symbols/config: `visionox_vtdr6130_on()` emits the entire initialization/programming stream, then exits sleep and enables display; probe sets 4 DSI lanes, `RGB888`, `MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_NO_EOT_PACKET | MIPI_DSI_CLOCK_NON_CONTINUOUS`; exposes one 1080x2400@144 mode.
- Dependencies/integration/risks/study: depends on regulators, reset GPIO, DSI multi-context helpers, and raw backlight DCS writes; integration is straightforward `prepare/unprepare/get_modes`; risk is heavy reliance on fixed vendor payloads with no validation, plus no brightness readback.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-widechips-ws2401.c`
- Purpose: SPI/MIPI-DBI DPI panel driver for WideChips WS2401 as used by Samsung LMS380KF01; unusual versus the DSI drivers because it bridges SPI control with DPI pixel transport.
- Important symbols/config: `struct ws2401` owns `mipi_dbi`, regulators, reset, and optional internal backlight; `ws2401_power_on()` unlocks “level 2” commands and programs power/gamma/panel registers; `get_modes()` sets bus format `MEDIA_BUS_FMT_RGB888_1X24` and negative-edge pixel drive.
- Dependencies/integration/risks/study: depends on SPI, MIPI DBI helpers, external or internal backlight, and DRM DPI connector type; probe briefly powers panel to read MTP IDs; risks are vendor “magic” command ordering, internal/external backlight branch changing password lock state, and support being explicitly hard-coded to one known panel.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-xinpeng-xpp055c272.c`
- Purpose: MIPI-DSI panel driver for Xinpeng XPP055C272 with a vendor-provided init sequence and a single fixed 720x1280 mode.
- Important symbols/config: `xpp055c272_init_sequence()` emits manufacturer-specific commands defined by `XPP055C272_CMD_*`; prepare explicitly enables `vci` then `iovcc`, pulses reset, runs init, exits sleep, waits 120 ms, and turns display on; probe uses 4-lane RGB888 video burst + LPM + no-EOT mode.
- Dependencies/integration/risks/study: depends on optional reset GPIO, two named regulators, and `drm_panel_of_backlight`; risk is the undocumented init table and relatively manual regulator unwinding/error paths; useful study point is the compact use of `mipi_dsi_multi_context` for serialized error accumulation.

## `sources/bpf-next/drivers/gpu/drm/panfrost/Kconfig`
- Purpose: Kconfig entry enabling the Panfrost DRM driver for ARM Mali Midgard/Bifrost GPUs.
- Important symbols/config: `CONFIG_DRM_PANFROST` is tristate; depends on `DRM`, `MMU`, ARM/ARM64 or `COMPILE_TEST`, and excludes `GENERIC_ATOMIC64`; selects DRM scheduler, GEM shmem helper, IOMMU LPAE support, devfreq, and coredump support.
- Dependencies/integration/risks/study: this file expresses the driver’s subsystem footprint up front: GEM shmem, devfreq/thermal, IOMMU, and scheduler are non-optional once built.

## `sources/bpf-next/drivers/gpu/drm/panfrost/Makefile`
- Purpose: Build manifest for the Panfrost module.
- Important symbols/config: `panfrost-y` aggregates core driver, device/power, devfreq, GEM/shrinker, GPU, job, MMU, perfcnt, and dump objects; `obj-$(CONFIG_DRM_PANFROST) += panfrost.o` binds them under the Kconfig symbol.
- Dependencies/integration/risks/study: useful as a subsystem map; absent files like `panfrost_perfcnt.c` exist in the build even if not shown here.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.c`
- Purpose: Devfreq/DVFS glue for Panfrost, tracking GPU busy/idle time and integrating OPP, regulator-backed frequency scaling, and thermal cooling.
- Important symbols/config: `panfrost_devfreq_update_utilization()` accumulates `busy_time`/`idle_time` guarded by a spinlock; `panfrost_devfreq_profile` polls every 50 ms using `simple_ondemand`; `panfrost_devfreq_init()` reads optional `speed-bin` NVMEM, installs OPP tables/regulators, captures `fast_rate`, sets governor thresholds, and registers cooling.
- Dependencies/integration/risks/study: tightly coupled with job submission via `record_busy/record_idle`; skips devfreq if more than one supply exists; risk: utilization math logs `busy / (total / 100)` and assumes nonzero total, though polling/reset sequencing likely makes divide-by-zero rare but worth auditing.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_devfreq.h`
- Purpose: Public state and API for Panfrost devfreq support.
- Important symbols/config: `struct panfrost_devfreq` stores devfreq handle, cooling handle, governor tuning, OPP-table presence, current/fast frequency, utilization timestamps, `busy_count`, and a spinlock.
- Dependencies/integration/risks/study: shared by device/job/driver code; `busy_count` is central to nested busy tracking and must stay balanced across submit, IRQ completion, suspend, and reset paths.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.c`
- Purpose: Core hardware bring-up/tear-down and PM orchestration for a `panfrost_device`.
- Important symbols/config: staged init helpers cover resets, clocks, regulators, multi-power-domain attachment, devfreq, MMIO mapping, GPU/MMU/JM/perfcnt, and GEM; `panfrost_exception_name()` maps UAPI exception codes; PM callbacks manage runtime/system suspend with feature bits `GPU_PM_RT`, `GPU_PM_CLK_DIS`, `GPU_PM_VREG_OFF`.
- Dependencies/integration/risks/study: this is the subsystem spine connecting all lower layers; integration relies on `pfdev->comp` SoC data from `panfrost_drv.c`; risks are complex unwind paths, AS/job reset interactions during PM, and feature-bit-driven divergence across SoCs.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.h`
- Purpose: Central Panfrost type and contract header.
- Important symbols/config: defines `panfrost_device`, `panfrost_mmu`, per-file private state, compatible data (`num_supplies`, PM domains, PM feature bits, GPU quirks), hardware feature storage, and the full Panfrost exception enum mirrored to userspace.
- Dependencies/integration/risks/study: nearly every source includes this; study `panfrost_device` fields to understand ownership boundaries: DRM base, clocks/regulators/reset, job/MMU/perfcnt, shrinker, devfreq, and reset workqueue are all rooted here.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_drv.c`
- Purpose: DRM driver entry point, ioctl surface, file lifecycle, debugfs/fdinfo hooks, compatible matching, and platform-driver registration.
- Important symbols/config: implements user ABI for param queries, BO create/map/madvise/label/sync/info, job submit, JM context create/destroy; `panfrost_drm_driver` is versioned at 1.6; `dt_match` maps compatibles to `panfrost_compatible` power/quirk data; `profiling` sysfs attribute toggles per-context cycle/time accounting.
- Dependencies/integration/risks/study: integrates DRM core with GEM/MMU/JM/devfreq/shrinker; notable risks are large ioctl attack surface, careful userspace-copy and reservation locking, and mixed legacy/new features gated by `unstable_ioctls` and priority permissions.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_drv.h`
- Purpose: Tiny shared header exposing the transparent-hugepage module parameter.
- Important symbols/config: `extern bool panfrost_transparent_hugepage;`.
- Dependencies/integration/risks/study: only meaningful when `CONFIG_TRANSPARENT_HUGEPAGE` paths in GEM init are enabled.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.c`
- Purpose: Devcoredump support for capturing GPU register state and active BO contents on job timeout/fault.
- Important symbols/config: `panfrost_core_dump()` is one-shot gated by module param `dump_core`; builds a vmalloc-backed dump containing register blocks, optional BO-to-physical-page map, and raw BO data, then emits it via `dev_coredumpv()`.
- Dependencies/integration/risks/study: invoked from job timeout handling; depends on GEM mappings/sgtables and dump format structs from external headers; risks are potentially large allocations during failure handling and the assumption that BO size aligns with `PAGE_SIZE`.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.h`
- Purpose: Minimal declaration header for coredump entry point.
- Important symbols/config: `void panfrost_core_dump(struct panfrost_job *job);`.
- Dependencies/integration/risks/study: intentionally narrow surface; only job code needs it.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_features.h`
- Purpose: Static hardware-feature taxonomy for Midgard/Bifrost GPU families.
- Important symbols/config: enumerates `enum panfrost_hw_feature` and per-model bitmasks such as `hw_features_t760`, `hw_features_g76`, `hw_features_g57`; `panfrost_has_hw_feature()` checks runtime-populated feature bitmaps.
- Dependencies/integration/risks/study: consumed heavily by GPU/JM/MMU logic to select workarounds and register programming; the model tables in `panfrost_gpu.c` combine these compile-time masks with probed GPU IDs.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.c`
- Purpose: Panfrost GEM/BO implementation on top of DRM shmem, including mappings into Panfrost MMU space, PRIME import/export, cache sync, BO labeling, THP setup, and debugfs accounting.
- Important symbols/config: `panfrost_gem_create()` interprets `PANFROST_BO_NOEXEC`, `PANFROST_BO_HEAP`, `PANFROST_BO_WB_MMAP`; `panfrost_gem_open/close()` allocate per-file MMU mappings with executable-boundary constraints; `panfrost_gem_sync()` performs explicit CPU-cache maintenance on non-WC, non-imported buffers; PRIME paths use custom dma-buf ops.
- Dependencies/integration/risks/study: tightly coupled with MMU, shrinker, debugfs, and ioctl layer; heap BOs are special, 2 MB rounded, lazily fault-mapped, and disallow WB mmap; main risks are mapping/refcount complexity and coherence subtleties around `map_wc` vs `wb_mmap`.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.h`
- Purpose: GEM object/mapping definitions and exported BO APIs.
- Important symbols/config: `struct panfrost_gem_object` extends shmem with mapping list, GPU usecount, heap RSS tracking, label state, and debugfs metadata; `struct panfrost_gem_mapping` couples a BO to one MMU VA node.
- Dependencies/integration/risks/study: this header is the contract between ioctl/job/MMU/shrinker code; understand `gpu_usecount`, `mappings.lock`, and label lifetime before reading the surrounding implementation.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem_shrinker.c`
- Purpose: Memory-reclaim integration for purgeable Panfrost GEM shmem objects.
- Important symbols/config: shrinker `count` walks `pfdev->shrinker_list`; `panfrost_gem_purge()` refuses in-use BOs, tears down GPU mappings under locks, and purges shmem pages; `scan` logs reclaimed bytes rate-limited.
- Dependencies/integration/risks/study: depends on GEM madvise state and MMU unmapping; risk is lock contention/order across shrinker, BO mappings, and reservation locks, though the code uses `trylock`/`SHRINK_STOP` to avoid deadlocks.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.c`
- Purpose: Low-level GPU block control: IRQ handling, soft/hard reset, model/feature identification, quirk programming, power on/off, and cycle/timestamp counters.
- Important symbols/config: `panfrost_gpu_soft_reset()` is foundational; `gpu_models[]` maps probed IDs/revisions to feature and issue bitmasks; `panfrost_gpu_init_features()` reads all hardware capability registers and selects coherency mode; `panfrost_gpu_power_on()` powers L2/shaders/tiler using ready polls.
- Dependencies/integration/risks/study: depends on register definitions, issue/feature tables, perfcnt hooks, PM runtime, and SoC vendor quirk callbacks; key risk is hardware-model matching accuracy, since wrong feature/issue bits affect MMU/job correctness.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.h`
- Purpose: Public GPU control API for reset/power/counters and init/fini.
- Important symbols/config: exposes `panfrost_gpu_init/fini`, reset/power helpers, suspend IRQ helper, counter/timestamp reads, and the Amlogic quirk hook.
- Dependencies/integration/risks/study: narrow but central; most higher layers manipulate GPU state only through these declarations.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_issues.h`
- Purpose: Catalog of hardware errata the driver actively cares about, plus per-model/per-revision issue masks.
- Important symbols/config: `enum panfrost_hw_issue` names scheduler/MMU/cache/power/protected-mode problems; macros like `hw_issues_t760_r0p1` and `hw_issues_g57_r0p0` feed runtime matching; `panfrost_has_hw_issue()` is the query helper.
- Dependencies/integration/risks/study: paired with `panfrost_features.h` and consumed widely in GPU/JM/MMU code; study this file alongside the quirk branches to understand why certain resets, stops, or config bits exist.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.c`
- Purpose: Job Manager scheduling/execution/reset layer, bridging DRM scheduler entities to Mali job slots, fences, IRQ completion, timeouts, and per-file JM contexts.
- Important symbols/config: `panfrost_job_hw_submit()` acquires runtime PM + MMU AS, records devfreq busy state, writes job chain/config/affinity, and starts hardware; `panfrost_jm_handle_irq()` dequeues done/failed jobs with two-subslot awareness; `panfrost_reset()` stops schedulers, soft-stops/cancels hardware jobs, balances PM/devfreq/cycle counters, resets the device, and resubmits survivors.
- Dependencies/integration/risks/study: most concurrency-heavy file in the subset, tied to GEM reservations, MMU AS refs, PM runtime, devfreq, coredump, and DRM scheduler; main risks are race-prone reset/IRQ paths, balanced fence/refcount cleanup, and job-slot semantics when jobchain disambiguation is absent.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_job.h`
- Purpose: Job-layer types and APIs.
- Important symbols/config: `struct panfrost_job` carries scheduler job, MMU/context refs, job chain pointer, BO mappings, completion fences, and optional profiling data; `NUM_JOB_SLOTS` is 3; `struct panfrost_jm_ctx` wraps one scheduler entity per slot.
- Dependencies/integration/risks/study: this header defines the data flow between ioctl submission, scheduler backend, IRQ completion, and reset handling.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.c`
- Purpose: Panfrost GPU MMU context management, page-table configuration, address-space assignment, fault handling, lazy heap mapping, and MMU IRQ handling.
- Important symbols/config: supports `ARM_MALI_LPAE` and forced `ARM_64_LPAE_S1`; `panfrost_mmu_ctx_create()` builds a 32 MB..4 GB DRM MM allocator and io-pgtable; `panfrost_mmu_as_get()` assigns/reclaims hardware ASIDs with LRU; MMU IRQ thread decodes faults and can resolve heap page faults by allocating/mapping 2 MB chunks in `panfrost_mmu_map_fault_addr()`.
- Dependencies/integration/risks/study: deeply coupled with GEM objects/mappings, PM runtime, GPU reset, and issue-feature handling; risks are high: AS lifetime, lock ordering, partial map/unmap correctness, and heap fault path assumptions around 2 MB granularity and shmem folio population.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.h`
- Purpose: Public MMU API for GEM/job/device code.
- Important symbols/config: declares map/unmap, init/fini/reset/suspend, AS refcounting, and MMU context get/put/create.
- Dependencies/integration/risks/study: this is the narrow boundary around a complex implementation; callers rely on it for both steady-state submission and teardown/reset recovery.
