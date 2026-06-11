## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.c`
Implements Nouveau device-private memory for SVM/HMM: allocation of VRAM-backed `MEMORY_DEVICE_PRIVATE` pages, migration between system RAM and VRAM, suspend/resume pin handling, and teardown eviction. Core state lives in `struct nouveau_dmem`, `nouveau_dmem_chunk`, and `nouveau_dmem_migrate`; important constants are `DMEM_CHUNK_SIZE`, `DMEM_CHUNK_NPAGES`, and `NR_CHUNKS`, which shape chunk granularity and free-page pools.

The code depends heavily on Linux HMM/migration APIs (`migrate_vma_*`, `migrate_device_*`, `dev_pagemap`, folios), Nouveau BO/channel/fence helpers, and NVIF copy-engine programming. `nvc0b5_migrate_copy()` and `nvc0b5_migrate_clear()` emit DMA copy/clear commands for Pascal+ copy engines; `nouveau_dmem_migrate_init()` gates the feature on supported DMA classes and `nouveau_dmem_init()` further gates it on Pascal-or-newer families.

Integration role: this is the VRAM side of unified virtual memory. `nouveau_dmem_migrate_vma()` moves CPU pages into VRAM and updates SVM PFN maps via `nouveau_pfns_map()`, while `nouveau_dmem_migrate_to_ram()` handles CPU faults on device-private pages and copies data back to system memory. `nouveau_dmem_suspend()`/`resume()` and `nouveau_dmem_fini()` hook into broader DRM lifecycle.

Risks/study notes: the file contains multiple `FIXME`s, including chunk reclaim, channel-idle synchronization, and better CPU-fault heuristics. `nouveau_dmem_chunk_alloc()` appears suspicious: it loops `for (i = 0; i < NR_CHUNKS; i++)` after allocating one chunk-sized `pagemap`, which is worth checking against expected PFN range usage. Error handling is mixed between `VM_FAULT_*`, `-EIO`, and `WARN_ON`, so failure paths during migration/teardown deserve careful tracing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.h`
Public interface for Nouveau DMEM support, compiled only when `CONFIG_DRM_NOUVEAU_SVM` is enabled. It exports lifecycle hooks (`nouveau_dmem_init/fini/suspend/resume`), VRAM migration entrypoint `nouveau_dmem_migrate_vma()`, and `nouveau_dmem_page_addr()` for turning a device-private page into a VRAM address.

Dependencies are minimal: forward declarations plus `nvif/os.h`. Integration role is to let core driver, SVM, and migration code call into DMEM without pulling implementation details into unrelated units.

Study note: the disabled-config branch only stubs lifecycle functions, not `nouveau_dmem_migrate_vma()` or `nouveau_dmem_page_addr()`, implying those callers are expected to be similarly config-gated elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dp.c`
Handles DisplayPort probing, capability discovery, link training, hotplug IRQ service, MST detection, and mode validation for Nouveau encoders. Major symbols are module param `nouveau_mst`, capability probing helpers (`nouveau_dp_probe_dpcd`, `nouveau_dp_probe_lttpr`), training helpers (`nouveau_dp_train_link`, `nouveau_dp_train`), and runtime checks (`nouveau_dp_link_check`, `nv50_dp_mode_valid`).

Dependencies include DRM DP helper APIs, MST manager support, AUX transactions, and Nouveau encoder/connector/NVIF outp abstractions. The code reads DPCD, LTTPR, supported link rates, downstream port info, sink count, and then publishes negotiated rate/lane constraints back to firmware via `nvif_outp_dp_rates()`.

Integration role: this is the DP policy layer between hardware-specific `nvif_outp_*` operations and DRM connector state. It decides SST vs MST, powers AUX on/off, retrains links after degradation, and validates modes against sink/branch bandwidth. Hotplug work also routes MST service or sink-count changes into `nouveau_connector_hpd()`.

Risks/study notes: a lot of state is protected by `outp->dp.hpd_irq_lock`, so concurrency with reprobe/resume matters. eDP is treated specially for non-hotpluggable behavior and rate-table parsing. Training fallback logic is iterative and hardware-sensitive; failures often only return `false`, so when debugging link issues, inspect the exact point of DPCD or `nvif_outp_dp_*` failure.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drm.c`
Main DRM driver entry/lifecycle implementation for Nouveau on PCI and Tegra platform devices. It defines module parameters (`config`, `debug`, `noaccel`, `modeset`, `atomic`, `runpm`), DRM file ops/ioctl dispatch, client/channel/fence initialization, probe/remove, suspend/resume/runtime PM, and driver registration.

Important symbols: `nouveau_cli_init/fini()` for per-client NVIF/MMU/VMM/scheduler setup; `nouveau_accel_init/fini()` for kernel channels, copy engine, and fences; `nouveau_drm_device_new/init/fini/del()` for object graph bring-up and teardown; and `nouveau_do_suspend()` / `nouveau_do_resume()` for coordinated PM. The ioctl table wires legacy ABI16, SVM, GEM, UVMM, and EXEC UAPIs into DRM core.

Dependencies span Linux PM/PCI/platform infrastructure, DRM core, TTM, NVIF/NVKM, Nouveau display, SVM/DMEM/UVMM, schedulers, and debugfs/hwmon/LED subsystems. Integration role is central orchestration: almost every other file here plugs into init/teardown or ioctl registration through this unit.

Risks/study notes: teardown comments explicitly admit client cleanup is not ideal for hot-unplug. Runtime PM and switcheroo interactions are delicate; many paths guard on `switch_power_state` and call `pm_runtime_*` around user entrypoints. The quirk disabling PCI PM on certain Intel bridges is an important platform workaround and explains why power-state bugs may appear outside core DRM logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drv.h`
Primary shared Nouveau DRM header. It defines driver version metadata, core structs (`nouveau_drm`, `nouveau_cli`, `nouveau_cli_work`), logging macros, utility helpers, and selected inline accessors for clients, UVMM/VMM, and NVKM subdevices.

`struct nouveau_drm` is the key integration map: it aggregates NVIF/NVKM handles, TTM/GEM state, fence/channel state, display, PM helpers, SVM/DMEM, hwmon, LED, and audio component registration. `struct nouveau_cli` encapsulates per-open-file client state, including device/MMU/VMM ownership and async deferred work tied to fences.

Dependencies include DRM, TTM, NVIF, Nouveau internal headers, and direct NVKM subdevice accessors. The file also documents ABI version history and warns that raw NVKM accessors (`nvxx_*`) are legacy escape hatches, especially problematic under GSP-RM.

Study notes: this header is the best high-level map for subsystem coupling. Locking boundaries are visible here (`clients_lock`, `client_mutex`, `audio.lock`, tile spinlock), which helps interpret concurrency in implementation files.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_encoder.h`
Defines encoder-side state used by Nouveau display code, especially DP and MST bookkeeping. `struct nouveau_encoder` embeds the DRM/I2C encoder, DCB output description, NVIF outp handle, connector link, mode state, audio state, and a large nested DP state block including DPCD, LTTPR caps, negotiated rates, link-training state, downstream port data, and `hpd_irq_lock`.

Dependencies include DRM DP/MST helpers, VBIOS DCB definitions, and older display pipeline headers. Integration role is to provide the shared encoder contract consumed by `nouveau_dp.c` and other display code; it also declares DP-related entrypoints and MST helpers.

Risks/study notes: the nested DP struct is stateful and cross-context, so the note on `hpd_irq_lock` is important. `caps.dp_interlace` is small but directly affects mode validation outcomes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.c`
Implements the newer EXEC ioctl path for VM_BIND/UVMM userspace. The file’s large doc comment is important: it defines the intended semantics for `DRM_NOUVEAU_VM_INIT`, `VM_BIND`, and `EXEC`, especially sparse mappings, deferred MMU programming, and syncobj-based async execution.

Core flow: `nouveau_exec_ioctl_exec()` validates ABI16 channel lookup and UVMM availability, copies user arrays (`nouveau_exec_ucopy()`), builds a `nouveau_exec_job`, and submits it to the Nouveau scheduler. `nouveau_exec_job_submit()` creates a fence and validates/locks GPUVM execution state; `nouveau_exec_job_run()` pushes IBs through GPFIFO and emits the HW fence; timeout kills the channel.

Dependencies are Nouveau job/scheduler abstractions, DRM GPUVM execution helpers, ABI16 channel ownership, fences, and GPFIFO submission. Integration role: this is the async execution counterpart to the UVMM/VM_BIND path, ensuring bind jobs and exec jobs compose through fences and scheduler credits.

Risks/study notes: the ioctl still depends on ABI16 channel tracking, so this “new” UAPI is not independent from legacy channel management. User-copy and bounds checks are explicit and worth following first when auditing security. Cleanup is split across `nouveau_job_*`, `kfree(exec_job->fence)`, and array frees, so ownership transfer after successful `nouveau_fence_emit()` is subtle.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.h`
Header for EXEC job data structures and helpers. It defines user-prepared `struct nouveau_exec_job_args`, runtime `struct nouveau_exec_job`, ioctl prototype, and `nouveau_exec_push_max_from_ib_max()`.

Integration role is narrow but important: it standardizes the scheduler-facing job container used by `nouveau_exec.c`. The inline push-count helper enforces a conservative IB limit so the ring does not run dry and leaves room for one HW fence slot.

Study note: the `push_max` formula is part of ABI-visible validation behavior because ioctl reject/accept depends on it.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.c`
Implements Nouveau’s DMA-fence integration for GPU channels. It supports both legacy polling waits and uevent-backed signaling, manages per-channel fence contexts, emits fences onto hardware channels, waits/synchronizes, and tears down pending fence state on channel death.

Key symbols: `struct nouveau_fence_chan` operations are consumed through `emit`, `sync`, `read`; `nouveau_fence_emit()`, `nouveau_fence_wait()`, `nouveau_fence_sync()`, and `nouveau_fence_context_*()` are the main APIs. Two `dma_fence_ops` variants exist: legacy and uevent-backed, selected by `nouveau_fence_priv->uevent`.

Dependencies include Linux `dma_fence`, NVIF events, Nouveau channels, and hardware-specific fence backend creation in other files. Integration role is cross-cutting: GEM pushbuf submission, EXEC jobs, deferred VMA cleanup, suspend/resume, and DMEM migration all rely on this synchronization layer.

Risks/study notes: RCU is used for `fence->channel`, so lifetime rules are nontrivial. `nouveau_fence_sync()` contains performance-sensitive reservation walking logic and tries to convert local waits into hardware sync where possible. Uevent signaling toggles `notify_ref` and `nvif_event_allow/block`, so event leaks or missed decrements would be high-value bugs to inspect.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.h`
Public fence definitions for Nouveau. It declares `struct nouveau_fence`, per-channel state `struct nouveau_fence_chan`, backend-vtable `struct nouveau_fence_priv`, common APIs, and prototypes for hardware-generation-specific fence constructors.

Dependencies are `dma-fence` and NVIF events. Integration role: it is the interface boundary between generic fence consumers and chipset-specific emit/read/sync implementations such as `nv10_fence_*`, `nv17_fence_*`, `nv50_fence_create()`, `gv100_fence_create()`.

Study note: `nouveau_fence(drm)` is a cast macro over `drm->fence`, so callers assume a backend has initialized that opaque storage correctly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.c`
Implements Nouveau GEM object lifecycle, mmap fault handling, legacy pushbuf submission, CPU prep/fini, and info queries. It bridges DRM GEM objects to Nouveau BO/TTM state and, on non-UVMM clients, manages per-client GPU VMAs.

Important pieces: `nouveau_gem_new()` allocates and initializes BO-backed GEM objects; `nouveau_gem_object_open/close()` manage per-file VMA creation/destruction; `nouveau_gem_ioctl_pushbuf()` handles the legacy submission path with validation, relocation patching, ring submission, and fence emission; `nouveau_ttm_fault()` hooks page faults through TTM.

Dependencies include TTM, DRM GEM helpers, Nouveau BO/VMM/fence/ABI16 code, and runtime PM. Integration role is dual: resource management for GEM objects and the older command-submission ABI distinct from `nouveau_exec.c`.

Risks/study notes: validation is complex and split across `validate_init`, `validate_list`, relocation application, and cleanup paths. UVMM and legacy GEM pushbuf are intentionally mutually exclusive in places (`nouveau_cli_disable_uvmm_noinit`, UVMM checks), which is central to understanding compatibility rules. User memory writes during relocation patching depend on kmap and reservation waits, so this path is important for robustness and security review.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.h`
Declares GEM-facing APIs and the `nouveau_gem_object()` cast helper. It exposes object lifecycle hooks, ioctl handlers, PRIME helpers, and `nouveau_gem_new()`.

Integration role is straightforward: shared declarations for GEM, PRIME, and ioctl registration. Dependencies are just the core Nouveau/GEM/BO headers.

Study note: this header shows the split between classic GEM ioctls (`new`, `pushbuf`, `cpu_prep`, `info`) and PRIME import/export support.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.c`
Registers and serves hwmon/sysfs telemetry and controls for temperature, fan, voltage, PWM, and power sensing. It builds a `hwmon_chip_info` with visibility/read/write callbacks and optional extra attribute groups for fan auto-point and PWM min/max controls.

Dependencies include Linux hwmon framework, ACPI guard, and NVKM thermal/voltage/iccsense subdevices. Integration role: optional auxiliary subsystem initialized from `nouveau_drm_device_init()` after display/TTM bring-up, exposing operational metrics through standard hwmon interfaces.

Risks/study notes: many reads return `-EINVAL` if runtime power is off, so userspace behavior depends on PM state. Capability checks are dynamic and rely on backend function pointers like `therm->attr_get/attr_set` and `fan_get`, which makes this file a thin adapter over NVKM subdevices rather than policy owner.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.h`
Tiny header defining `struct nouveau_hwmon`, accessor `nouveau_hwmon()`, and init/fini prototypes. Integration role is just storing hwmon registration state under `nouveau_drm`.

Study note: include guard name is `__NOUVEAU_PM_H__`, which is slightly misleading for an hwmon header.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ioc32.c`
Compatibility wrapper for 32-bit ioctls on 64-bit kernels. It currently defers almost everything to `drm_compat_ioctl()` for non-driver commands or `nouveau_drm_ioctl()` for driver commands; the old per-ioctl compat table is effectively disabled under `#if 0`.

Dependencies are DRM ioctl compat machinery and `nouveau_ioctl.h`. Integration role is minimal but ABI-relevant: it is the `.compat_ioctl` hook in the DRM file ops.

Study note: because the custom compat dispatch table is dead code, current compatibility behavior depends on whether generic DRM and Nouveau’s native ioctl handling are naturally layout-compatible.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ioctl.h`
Simple declarations for `nouveau_compat_ioctl()` and `nouveau_drm_ioctl()`. It is the narrow interface between ioctl implementation sites and users such as file ops / compat shims.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_led.c`
Implements support for the NVIDIA logo LED through Linux LED class. It reads/writes PWM divider and duty registers (`0x61c880`, `0x61c884`) directly via NVIF MMIO and registers a `led_classdev` named `nvidia-logo` when a DCB GPIO entry indicates the feature exists.

Dependencies include LED class and NVKM GPIO discovery. Integration role is optional platform nicety initialized and suspended/resumed from the main DRM lifecycle.

Risks/study notes: direct register pokes are justified in comments but bypass a higher-level abstraction; any hardware routing changes would break assumptions. Brightness math uses a fixed 27 MHz input clock and 100 Hz PWM frequency.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_led.h`
Header for LED support, defining `struct nouveau_led`, accessor `nouveau_led()`, and config-gated init/suspend/resume/fini APIs. When `CONFIG_LEDS_CLASS` is unreachable, no-op inline stubs preserve call sites.

Integration role is standard optional-subsystem encapsulation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.c`
Implements Nouveau TTM resource backing via NVIF memory objects and VMM mapping. `nouveau_mem_map()` selects per-VMM-class map arguments, `nouveau_mem_host()` allocates host/GART memory descriptors from TTM pages or SG tables, `nouveau_mem_vram()` allocates VRAM memory objects, and `nouveau_mem_del/fini()` clean up NVIF resources and VMAs.

Dependencies are TTM, NVIF MMU/VMM/MEM classes, and Nouveau MMU type selection from `drm->ttm`. Integration role: this is a low-level memory-object adapter between TTM placement/resource management and the GPU-visible NVIF memory model.

Risks/study notes: host allocation logic conditionally strips `kind`/`comp` depending on MMU capabilities, including remapping `kind` on GF100+ when compression is unsupported. The code assumes MMU class-specific ctor argument formats; unsupported class cases `WARN_ON(1)` and return `-ENOSYS`, so bring-up on new MMU classes needs updates here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.h`
Declares `struct nouveau_mem`, embedding `ttm_resource` plus NVIF memory/VMA handles, and exports the allocation/mapping helpers used by TTM-facing code. Also declares `nouveau_mem_map_fixed()` although its implementation is not visible in this prompt.

Integration role is to define the private TTM resource shape for Nouveau memory managers.

Study note: absence of visible `nouveau_mem_map_fixed()` here means any analysis of fixed-address mappings must stay deferred.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_nvif.c`
Defines the NVIF driver backend that talks directly to linked-in NVKM rather than an external transport. It provides map/unmap/ioctl/suspend/resume callbacks and packages them into `nvif_driver_nvkm`.

Dependencies are core NVKM client/ioctl/object routines plus NVIF abstractions. Integration role is foundational but compact: this is the transport layer used by `nvif_driver_init()` in the DRM bring-up path, allowing higher-level NVIF objects to operate against in-kernel NVKM.

Study note: event delivery converts NVKM event results back from `nvif_event->func`, so this file is the bridge for async notifications as well as control calls.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_platform.c`
Platform-driver wrapper for Tegra-based Nouveau devices. `nouveau_platform_probe()` fetches `nvkm_device_tegra_func` match data and delegates to `nouveau_platform_device_create()`, while suspend/resume forward to `gk20a_devfreq_*` when PM sleep is enabled.

Dependencies include OF match tables and Tegra devfreq support. Integration role: platform analogue to PCI probe/remove, with SoC-specific match data such as `iommu_bit`, `require_vdd`, and `require_ref_clk`.

Study note: most heavy lifting still lives in shared DRM init paths; this file mainly binds firmware/DT configuration to that common core.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_platform.h`
Tiny header exporting `nouveau_platform_driver` and including `nouveau_drv.h`. Integration role is just declaration sharing for platform registration in `nouveau_drm.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_prime.c`
Implements PRIME/dma-buf interop for Nouveau GEM objects. It converts TTM pages to SG tables, imports foreign dma-bufs into GART-backed Nouveau BOs sharing the exporter’s reservation object, pins/unpins imported buffers, and exports shareable BOs after `ttm_bo_setup_export()`.

Dependencies are dma-buf, DRM PRIME helpers, TTM, and Nouveau BO/GEM logic. Integration role: standard cross-device buffer sharing path parallel to normal GEM allocation.

Risks/study notes: `nvbo->no_share` blocks export with `-EPERM`, matching the “no share” GEM domain semantics. Import path always allocates GART-backed memory, so imported buffers are not mirrored as VRAM objects here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_reg.h`
Large register-definition header for legacy and NV50+ hardware blocks: PFB, PFIFO, PGRAPH, display, AUX, PMC, user channels, and assorted bitfields. It contains no executable logic, but it is ABI/binary-tooling relevant because it defines the magic offsets and field masks used by low-level MMIO paths elsewhere.

Dependencies are implicit only. Integration role: shared hardware reference for older direct-register code paths, display, FIFO, and channel handling.

Study note: this is a partial import with explicit comment saying rules-ng is the fuller source of truth. When reverse-mapping a magic register access in Nouveau, this header is the first local lookup point.
