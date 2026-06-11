## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.c`
- Purpose: implements Panfrost userspace performance-counter lifecycle: init/fini, per-file enable/disable, sample dump, and cleanup on file close.
- Important symbols: `struct panfrost_perfcnt` tracks the active owner, mapped GEM buffer, CPU vmap, buffer size, mutex, and completion; `panfrost_perfcnt_dump_locked()` programs `GPU_PERFCNT_BASE_*`, triggers `GPU_CMD_PERFCNT_SAMPLE`, and waits for interrupt-driven completion; `panfrost_perfcnt_enable_locked()` allocates a shmem BO, maps it into the caller MMU AS, clears counters/caches, enables block masks, and handles Bifrost counter-set selection plus HW issue `8186`.
- Dependencies/integration: tied to DRM file private state, Panfrost GEM/MMU mapping helpers, runtime PM, GPU register writes from `panfrost_regs.h`, and IRQ callbacks `panfrost_perfcnt_sample_done()` / `panfrost_perfcnt_clean_cache_done()` that complete the dump sequence.
- Risks/study notes: single-owner design enforced by `perfcnt->user` means cross-process contention returns `-EBUSY`; timeouts are hardcoded to 1s and propagate as `-ETIMEDOUT`; buffer sizing depends on GPU feature topology and differs sharply between v4 and older layouts; correctness relies on strict enable/dump/disable ordering under `perfcnt->lock`.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.h`
- Purpose: public interface for the Panfrost perf-counter module.
- Important symbols: exports init/fini, per-file close hook, two IRQ completion helpers, and the two user IOCTL entry points.
- Dependencies/integration: included by other Panfrost blocks that dispatch IRQ completion or wire IOCTL/file-close paths.
- Study notes: header is intentionally thin; behavior and locking contract live entirely in `panfrost_perfcnt.c`.

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_regs.h`
- Purpose: register map and bitfield definitions for Panfrost GPU, job, and MMU blocks, plus `gpu_read/gpu_write` access macros.
- Important symbols/config: perf-counter registers (`GPU_PERFCNT_BASE_*`, `GPU_PERFCNT_CFG`, `GPU_PRFCNT_*_EN`), interrupt bits including `GPU_IRQ_PERFCNT_SAMPLE_COMPLETED` / `GPU_IRQ_CLEAN_CACHES_COMPLETED`, command opcodes such as `GPU_CMD_PERFCNT_SAMPLE`, `GPU_CMD_CLEAN_CACHES`, and extensive MMU/job-slot address macros.
- Dependencies/integration: foundational header consumed by many Panfrost units; perf-counter code directly relies on the perf-related offsets and IRQ bits defined here.
- Risks/study notes: this file mixes multiple hardware generations/features in one namespace, so callers must gate usage with feature checks; access macros are raw MMIO and carry no ordering/locking on their own.

## `sources/bpf-next/drivers/gpu/drm/panthor/Kconfig`
- Purpose: Kconfig entry for the Panthor DRM driver targeting CSF-based Mali/Immortalis GPUs.
- Important configuration: `CONFIG_DRM_PANTHOR` is tristate, depends on DRM, MMU, supported CPU arches, and excludes `GENERIC_ATOMIC64`; selects devfreq, GEM shmem, GPUVM, DRM scheduler, and LPAE IOMMU pieces.
- Integration role: defines the build-time feature envelope and pulls in subsystem requirements the source files assume exist.
- Study notes: help text explicitly scopes Panthor to CSF Valhall GPUs and notes some Valhall parts remain on Panfrost.

## `sources/bpf-next/drivers/gpu/drm/panthor/Makefile`
- Purpose: build manifest for Panthor object aggregation.
- Important symbols/config: `panthor-y` lists the core compilation units; `obj-$(CONFIG_DRM_PANTHOR)` emits `panthor.o`; `CFLAGS_panthor_gpu.o := -I$(src)` gives `panthor_gpu.c` local include path access.
- Integration role: reflects the driver’s major subsystems: device, FW, GPU, MMU, power, scheduler, GEM, heap, devfreq.
- Study notes: only `panthor_gpu.o` gets extra include flags here, likely for local trace/header generation needs.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.c`
- Purpose: implements GPU DVFS integration through Linux devfreq and OPP.
- Important symbols: `struct panthor_devfreq` stores devfreq handle, simple-ondemand governor data, busy/idle accounting, and a spinlock; `panthor_devfreq_get_dev_status()` samples utilization and resets counters each polling window; `panthor_devfreq_init()` wires OPP tables, optional SRAM regulator, initial OPP selection, fastest rate discovery, governor thresholds, and optional thermal cooling registration.
- Dependencies/integration: uses clock rate from `ptdev->clks.core`, runtime busy/idle notifications from `panthor_devfreq_record_busy/idle()`, devm OPP/regulator helpers, and exposes current frequency for fdinfo.
- Risks/study notes: utilization percentage debug print divides by `status->total_time / 100`, so zero/very small windows deserve scrutiny; regulator handling intentionally keeps supplies enabled for device lifetime; if no devfreq device is created, all record/get helpers become silent no-ops.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_devfreq.h`
- Purpose: declares the Panthor devfreq API.
- Important symbols: init, suspend/resume, busy/idle accounting, and frequency query entry points; forward-declares `struct panthor_devfreq`.
- Integration role: consumed by device bring-up, PM paths, scheduler/usage tracking, and fdinfo reporting.
- Study notes: API is intentionally narrow; the implementation owns policy and internal accounting state.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.c`
- Purpose: central device lifecycle and PM coordinator for Panthor.
- Important symbols: `panthor_device_init()` sequences SoC data lookup, mutex/completion setup, dummy flush page allocation, reset workqueue, clocks/power domains/devfreq, MMIO mapping, runtime PM, then HW/power/GPU/coherency/MMU/FW/scheduler init and DRM registration; `panthor_device_unplug()` serializes one-time unplug and cascades subsystem shutdown; `panthor_device_resume()` / `panthor_device_suspend()` coordinate clocks, devfreq, MMIO-user mappings, reset recovery, and per-block suspend/resume.
- Dependencies/integration: integrates nearly every Panthor subsystem plus runtime PM and DRM anon-inode VM mappings for userspace MMIO pages.
- Risks/study notes: reset/unplug paths are concurrency-heavy and rely on `drm_dev_enter()` plus `unplug.done`; MMIO mapping correctness depends on `pm.mmio_lock` and `unmap_mapping_range()` around PM state transitions; `panthor_exception_name()` maps sparse exception codes via array-designated initializers, so unknown codes intentionally collapse to a generic string.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.h`
- Purpose: shared core types, inline helpers, and IRQ-generation macros for the driver.
- Important symbols: `struct panthor_device` aggregates DRM base device plus clocks, hardware blocks, reset/PM/unplug state, profiling mask, and optional debugfs GEM tracking; `struct panthor_file` stores per-open VM/group pools and stats; `panthor_device_resume_and_get()` wraps runtime PM recovery; `PANTHOR_IRQ_HANDLER()` auto-generates raw/threaded IRQ handlers, suspend/resume helpers, and event-mask update helpers.
- Dependencies/integration: included broadly across Panthor; provides the common MMIO accessors (`gpu_read/write*`) and polling macros used everywhere.
- Risks/study notes: the IRQ macro encodes substantial concurrency behavior and assumes hardware-specific handler functions only process status bits already masked/latched; PM recovery uses `recovery_needed` atomics to force RPM back to suspended after resume failure.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_drv.c`
- Purpose: top-level DRM driver, IOCTL layer, per-file open/close, mmap routing, fdinfo/debugfs hooks, and platform driver/module entry.
- Important symbols: user-object compatibility helpers (`panthor_set_uobj`, `panthor_get_uobj_array`, `PANTHOR_UOBJ_*` macros); submission machinery (`struct panthor_submit_ctx`, syncobj signal/wait tracking, dependency wiring, batched job push); many IOCTL handlers for device queries, VM/BO/group/heap operations, BO label/sync/info, and MMIO-offset control; `panthor_mmap()` remaps user-chosen MMIO offsets to the kernel canonical region.
- Dependencies/integration: bridges uAPI structs from `drm/panthor_drm.h` into job, VM, GEM, heap, MMU, and devfreq subsystems; platform probe delegates to `panthor_device_init()`.
- Risks/study notes: backward/forward uAPI compatibility is explicit through minimum-size logic and per-element `copy_struct_from_user`; submission ordering depends on reservation locking before arming/pushing jobs; privileged group priorities require `CAP_SYS_NICE` or DRM master; ioctl flag validation is scattered and worth auditing for consistency.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_drv.h`
- Purpose: tiny shared declaration header for driver-global knobs.
- Important symbols: `extern bool panthor_transparent_hugepage`.
- Integration role: used by GEM code to honor the module parameter exported in `panthor_drv.c`.
- Study notes: current scope is minimal; the 2025 copyright suggests recent addition.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.c`
- Purpose: firmware loader, shared-interface parser, MCU boot/reset/watchdog control, and FW IRQ handling for CSF GPUs.
- Important symbols: firmware binary parsing structs and helpers (`panthor_fw_binary_iter*`, section/build-info loaders); `struct panthor_fw` holds MCU VM, loaded sections, shared interface pointers, watchdog work, waitqueue, boot flag, and IRQ state; `panthor_fw_load()` validates header/version and loads interface sections into kernel BOs mapped into the FW VM; `panthor_fw_start/stop/pre_reset/post_reset` control MCU lifecycle and fast-vs-slow reset behavior; `panthor_fw_wait_acks()` underpins global/CSG request acknowledgement waits.
- Dependencies/integration: depends on GPU register access, VM/GEM mapping, scheduler event reporting, runtime reset flow, doorbells/register definitions, and FW interface layouts from `panthor_fw.h`.
- Risks/study notes: parser is defensive about alignment, bounds, and unsupported flags, but optional/ignored entry types mean some firmware metadata is intentionally skipped; shared sections are CPU-mapped and partially uncached/write-combined, which is why interface req updates use spinlock-protected plain stores instead of atomic cmpxchg; watchdog ping failure escalates to device reset.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.h`
- Purpose: definition of the host<->firmware shared-memory ABI and FW helper API.
- Important symbols/config: interface structs for global, CSG, and CS control/input/output blocks; request/event bit masks (`GLB_*`, `CSG_*`, `CS_*`), state encodings, perfcnt-related FW fields, and helper macros `panthor_fw_toggle_reqs`, `panthor_fw_update_reqs`, `panthor_fw_update_reqs64`; exported accessors/wait helpers and inline suspend/resume aliases.
- Dependencies/integration: consumed by FW management, scheduler, heap, and queue setup code to interpret shared memory exactly.
- Risks/study notes: comments call out a key implementation constraint: req fields are updated under spinlock because interface memory is not safely amenable to atomic cmpxchg on current mappings; this header is effectively the internal firmware ABI contract.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.c`
- Purpose: Panthor GEM/shmem object implementation, kernel-only BO helpers, PRIME interop, BO labeling, cache-sync IOCTL backend, and debugfs BO accounting.
- Important symbols: `panthor_gem_init()` optionally enables a hugepage-backed GEM mount; `should_map_wc()` picks WC vs cached CPU mappings based on coherence and BO flags; `panthor_kernel_bo_create/destroy()` create GEMs mapped into a specific VM and labeled for kernel use; custom dma-buf ops add begin/end CPU access sync; `panthor_gem_sync()` performs per-range CPU cache maintenance for non-imported cached BOs.
- Dependencies/integration: tightly coupled to `panthor_vm`, FW memory allocation, GEM shmem helpers, dma-buf, and the `panthor_transparent_hugepage` module parameter.
- Risks/study notes: coherence handling is subtle and documented inline, especially for zeroed shmem pages and uncached mappings; exclusive-VM GEMs cannot be PRIME-exported; kernel BO destruction assumes the BO’s reservation object matches the VM root GEM contract.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.h`
- Purpose: shared GEM object/kernel-BO definitions and helper prototypes.
- Important symbols: `struct panthor_gem_object` extends `drm_gem_shmem_object` with exclusive-VM root binding, user-visible BO flags, label state, and optional debugfs metadata; `struct panthor_kernel_bo` wraps a GEM object plus VM, VA node, and kernel vmap; inline helpers cover cast, GPU VA/size lookup, and vmap/vunmap.
- Dependencies/integration: used by FW, heap, MMU, and ioctl code needing VM-bound private BOs or user GEM operations.
- Study notes: labels are protected by a mutex and may be user or kernel assigned; debugfs usage/state flag enums define the BO inspection vocabulary.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.c`
- Purpose: manages the GPU hardware block proper: IRQs, faults, cache flushes, soft reset, and L2 power transitions.
- Important symbols: `struct panthor_gpu` holds IRQ state, pending request bitmap/waitqueue, and cache-flush mutex; `panthor_gpu_irq_handler()` clears IRQs, traces power changes, logs faults, and wakes request waiters; `panthor_gpu_flush_caches()` serializes flush commands and waits on `GPU_IRQ_CLEAN_CACHES_COMPLETED`; `panthor_gpu_soft_reset()` waits for `GPU_IRQ_RESET_COMPLETED`; `panthor_gpu_suspend/resume()` coordinate IRQ state and L2 handling.
- Dependencies/integration: relies on hardware ops/wrappers from `panthor_device.h` and register definitions from `panthor_regs.h`; reset and FW/PM code call into these helpers or their hardware-op wrappers.
- Risks/study notes: pending request bookkeeping is shared between IRQ and wait paths; timeout handling sometimes checks raw IRQ state to distinguish missed wakeups from true timeouts; cache-flush failure schedules a full device reset.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.h`
- Purpose: public GPU-block API and convenience macros for block power control.
- Important symbols: init/unplug/suspend/resume, L2 power helpers, cache flush, soft reset, power-change tracing toggles, plus `panthor_gpu_power_on/off` macros that assemble register arguments.
- Integration role: called from HW abstraction, power management, and reset code.
- Study notes: the macros encode the convention that register names are derived from block type tokens like `L2`.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.c`
- Purpose: manages per-VM tiler heap contexts and dynamically allocated heap chunks used by the GPU tiler.
- Important symbols: `struct panthor_heap_pool` owns an xarray of heaps plus a kernel BO containing GPU heap-context records; `panthor_heap_create()` validates chunk geometry, allocates initial chunks, zeros a GPU context slot, and returns both heap-context VA and first-chunk VA; `panthor_heap_grow()` allocates more chunks subject to in-flight/max-chunk limits; `panthor_heap_return_chunk()` and destroy paths reclaim chunk BOs.
- Dependencies/integration: uses VM-bound kernel BOs from GEM/MMU code, GPU cache-line sizing from `gpu_info.l2_features`, and is invoked from heap-related ioctls/FW fault-handling paths.
- Risks/study notes: heap context stride must be GPU cache-line aligned; returned/grown chunk VAs encode size in low bits; grow currently uses blocking allocation and explicitly notes this is suboptimal for OOM/exception responsiveness.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.h`
- Purpose: exports heap and heap-pool APIs.
- Important symbols: create/destroy for heaps and pools, refcount get/put, size query, grow, and return-chunk helpers.
- Integration role: used by VM/IOCTL/scheduler-side code that owns heap lifetime or reacts to FW tiler allocation events.
- Study notes: API exposes only handles and GPU VAs; heap internals remain private to `panthor_heap.c`.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.c`
- Purpose: hardware-generation binding and GPU identity discovery layer.
- Important symbols: `panthor_hw_match[]` maps GPU architecture-major ranges to `panthor_hw` ops tables (`v10` uses GPU-block reset/L2 ops; `v14` switches to power-controller ops); `panthor_hw_info_init()` fills `ptdev->gpu_info` from registers and logs model/features; `get_gpu_model_name()` derives marketing names from GPU ID, shader count, and ray-intersection capability; `panthor_hw_power_status_register/unregister()` toggle power IRQ tracing across all bound devices.
- Dependencies/integration: sits between raw registers and higher-level device init; depends on `panthor_gpu`, `panthor_pwr`, register macros, and optional `nvmem` override of `shader_present`.
- Risks/study notes: architecture support is explicit and bounded; unsupported `gpu_id` majors fail binding with `-EOPNOTSUPP`; some model-name selection is heuristic on shader-count thresholds, not just product ID.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.h`
- Purpose: small hardware-abstraction interface for per-generation operations.
- Important symbols: `struct panthor_hw_ops`, `struct panthor_hw`, init/profiling registration prototypes, and inline wrappers for soft reset and L2 power ops; `panthor_hw_has_pwr_ctrl()` gates arch-14+ behavior.
- Integration role: lets the rest of the driver call uniform reset/power operations without open-coding architecture checks.
- Study notes: abstraction is narrow and currently focused on reset/L2/power-trace behavior rather than full register differences.
