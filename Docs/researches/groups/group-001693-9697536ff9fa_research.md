## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma.c`
- Purpose: core implementation of i915 VMA lifecycle for GEM objects bound into an address space: creation/lookup, page-view materialization, GTT insertion, bind/unbind, pin/unpin, iomap, active tracking, and deferred destruction.
- Important symbols: `i915_vma_instance()` enforces singleton-per-`(obj, vm, view)` via rb-tree lookup plus `vma_create()`; `i915_vma_pin_ww()` is the main slow path that gets pages, allocates address space, binds PTEs, and pins; `i915_vma_bind()` and `__i915_vma_evict()` are the bind/unbind pivots; `i915_vma_get_pages()` / `i915_vma_put_pages()` manage view-specific SG tables; `i915_vma_close()` / `i915_vma_parked()` implement delayed teardown for closed per-ppGTT VMAs.
- Dependencies/configuration: tightly coupled to GEM object page pinning, DRM MM, dma-fence / `i915_active`, GT runtime PM, fence regs, GGTT/PPGTT backends through `vma->ops`, and optional debug/selftest paths under `CONFIG_DRM_I915_DEBUG_GEM`, `CONFIG_DRM_I915_ERRLOG_GEM`, `CONFIG_DRM_I915_SELFTEST`.
- Integration role: sits between GEM objects and VM backends. It translates object backing into bindable resources, tracks CPU/GPU access ordering, and coordinates async bind/unbind with `i915_vma_resource`.
- Risks: lock ordering and refcounting are delicate (`obj->vma.lock`, `vm->mutex`, reservation locks, runtime PM); async bind/unbind mixes worker fences with page lifetime accounting; view-specific SG generation for rotated/remapped/partial mappings is easy to get wrong; error recovery must clear `resource`, nodes, and page refs consistently.
- Study notes: trace the hot path `i915_vma_pin()` -> `i915_vma_pin_ww()` -> `i915_vma_insert()` -> `i915_vma_bind()` and the teardown `i915_vma_unbind()` -> `__i915_vma_unbind()` -> `__i915_vma_evict()`. Pay attention to `pages_count` encoding and the distinction between pin count, bind flags, and active fences.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma.h`
- Purpose: public/internal interface for VMA operations plus fast inline helpers for flags, pinning, offsets, GGTT traits, iomap/fence helpers, and active-resource access.
- Important symbols: `i915_vma_move_to_active()`, `i915_vma_pin[_ww]()`, `i915_vma_unbind[_async]()`, `i915_vma_sync()`, `i915_vma_get_current_resource()`, plus inline accessors such as `i915_vma_offset()`, `i915_vma_size()`, `i915_vma_is_ggtt()`, `i915_vma_is_bound()`, `i915_vma_pin_count()`.
- Dependencies/configuration: depends on `i915_vma_types.h` for struct layout, `i915_vma_resource.h` for resource handoff, `i915_active.h`, request/fence types, and DRM MM allocation state.
- Integration role: defines the contract used by other i915 subsystems to manipulate VMAs without duplicating flag arithmetic or layout knowledge.
- Risks: many helpers assume preconditions such as allocated `drm_mm_node`, GGTT-only use, or caller-held locks; misuse can trip `GEM_BUG_ON()` rather than return errors.
- Study notes: treat `flags` as a packed field carrying pin count and state bits. The inline math around guard pages (`__i915_vma_offset/size`) is central to understanding why `node.start/node.size` differ from GPU-visible range.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.c`
- Purpose: manages `i915_vma_resource`, a snapshot of bind state that survives past VMA lifetime events until async unbind completes.
- Important symbols: `i915_vma_resource_unbind()` publishes an unbind fence and inserts the resource into the VM pending-unbind interval tree if it cannot complete immediately; `i915_vma_resource_bind_dep_sync()` / `_await()` block or chain new binds against overlapping pending unbinds; `i915_vma_resource_unbind_work()` performs backend `unbind_vma()`.
- Dependencies/configuration: uses dma-fence, `i915_sw_fence`, VM mutex protection, runtime PM wakerefs, interval-tree helpers, and refcounted SG tables. Uses workqueues for deferred unbind execution.
- Integration role: solves overlap hazards between old unbinds and new binds in the same VA range, especially for async unbind.
- Risks: removal from the interval tree happens from worker context after fence completion, so callers must not hold `vm->mutex` while waiting globally; `hold_count`, fence refs, and `vm` lifetime must stay synchronized.
- Study notes: focus on the interval tree macros and the split between fence publication, signalling hold/release, and actual PTE rewrite. The “pending unbinds” model is the key abstraction.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_resource.h`
- Purpose: type definitions and API for VMA bind/unbind resource snapshots.
- Important symbols: `struct i915_vma_bindinfo` stores async-bind-only inputs; `struct i915_vma_resource` stores unbind fence, dependency fence, VM/range metadata, backend ops/private pointer, and flags like `immediate_unbind`, `needs_wakeref`, `skip_pte_rewrite`; inline `i915_vma_resource_init()` populates the snapshot.
- Dependencies/configuration: depends on dma-fence, refcounting, runtime PM, SG-table wrappers, and backend `i915_vma_ops`.
- Integration role: backend-facing transport object between VMA code and address-space ops, especially when bind/unbind outlive the original call frame.
- Risks: comments note dual-purpose fields and TODOs around `bi`/`private`; lifetime rules are strict because `vm` is non-refcounted inside the resource and only valid until unbind teardown clears it.
- Study notes: the distinction between `start`, `node_size`, `vma_size`, and `guard` mirrors VMA guard-page semantics; `bi.pages_rsgt` is what makes delayed object destruction safe for async paths.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_types.h`
- Purpose: defines `struct i915_vma`, VMA flag packing, and compile-time invariants for GTT view union layout.
- Important symbols: `assert_i915_gem_gtt_types()` enforces that partial/rotated/remapped view union layouts stay memcmp-safe; `struct i915_vma` contains DRM MM node, VM/object pointers, page/iomap/fence state, view, active tracking, `pages_count`, and list/rb-tree links.
- Dependencies/configuration: depends on GEM object types, DRM MM, GTT view types, and `i915_vma_resource`.
- Integration role: canonical shared layout used by VMA implementation, callers, and selftests.
- Risks: `flags` packs pin count and state bits in one atomic; `pages_count` also encodes bias/active binds. Any change here has cross-file consequences in inline helpers and accounting math.
- Study notes: the big conceptual split is between allocation metadata (`node`, `guard`, `size`), runtime state (`flags`, `active`, `resource`), and view-specific mapping (`gtt_view`, `pages`).

## `sources/bpf-next/drivers/gpu/drm/i915/i915_wait_util.h`
- Purpose: generic wait/polling macros for sleeping and atomic contexts used across i915 register and condition waits.
- Important symbols: `__wait_for()` performs exponential backoff sleep polling with final recheck; `_wait_for_atomic()` busy-spins with optional preemption pinning and CPU migration accounting; wrappers `wait_for`, `wait_for_us`, `wait_for_atomic_us`.
- Dependencies/configuration: uses `ktime_get_raw`, `local_clock`, `usleep_range`, `cpu_relax`, and debug gating under `CONFIG_DRM_I915_DEBUG`, `CONFIG_PREEMPT_COUNT`, `!CONFIG_PREEMPT_RT`.
- Integration role: shared low-level utility to standardize timeout semantics and avoid open-coded polling loops.
- Risks: macro-based API evaluates conditions in caller context; misuse in wrong sleep/atomic context can deadlock or warn. Timeouts are constant-expression sensitive in some wrappers.
- Study notes: the explicit barrier before condition checks is intentional. Also note the split between long waits that may sleep and short waits that should spin.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.c`
- Purpose: platform-specific clock-gating and hardware-workaround programming for Intel display/GT blocks during init.
- Important symbols: per-platform init functions (`gen9_init_clock_gating`, `bdw_init_clock_gating`, `bxt_init_clock_gating`, etc.), `intel_clock_gating_init()` to run the chosen hook, and `intel_clock_gating_hooks_init()` to select a function table by platform macros.
- Dependencies/configuration: heavily register-driven via `intel_uncore_{read,write,rmw}`, platform detection macros (`IS_SKYLAKE`, `GRAPHICS_VER`), display/GT register headers, and PCH/display helpers.
- Integration role: centralizes a large set of WA programming sequences keyed by platform generation/stepping; other init code just calls the generic hook entrypoints.
- Risks: sequencing and platform guards matter because many writes are workaround-specific and some are stepping-limited; wrong selection can cause hangs, underruns, or display corruption.
- Study notes: this file is best read as a platform dispatch table plus per-platform WA bundles. `gen9_init_clock_gating()` is a shared base for several later platforms.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_clock_gating.h`
- Purpose: minimal header exposing clock-gating hook setup and execution entrypoints.
- Important symbols: `intel_clock_gating_init()` and `intel_clock_gating_hooks_init()`.
- Dependencies/configuration: opaque `struct drm_device`; implementation is entirely in the `.c` file.
- Integration role: separates hook selection from later initialization call sites.
- Risks: none in the header itself; correctness depends on calling `hooks_init` before `init`.
- Study notes: use this header as the public surface for the otherwise platform-private clock-gating logic.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_cpu_info.c`
- Purpose: isolates CPU-family matching logic from platform naming to avoid collisions with asm `INTEL_*` identifiers.
- Important symbols: `g8_cpu_ids[]` and `intel_match_g8_cpu()`, with an always-false stub outside `CONFIG_X86`.
- Dependencies/configuration: only meaningful under `CONFIG_X86`; relies on `x86_match_cpu()` and `X86_MATCH_VFM`.
- Integration role: provides a small runtime predicate for CPU-based workarounds unrelated to PCI GPU platform IDs.
- Risks: CPU list is static and needs updating if the workaround scope changes; non-x86 builds silently return false.
- Study notes: this is intentionally narrow. The comment says it exists specifically for “G8 workaround” matching.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_cpu_info.h`
- Purpose: declaration header for CPU-family matching helper.
- Important symbols: `bool intel_match_g8_cpu(void);`
- Dependencies/configuration: only `<linux/types.h>`.
- Integration role: small abstraction boundary so callers do not depend on x86 headers.
- Risks: none in header.
- Study notes: this file’s value is namespace isolation, not complexity.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.c`
- Purpose: runtime/device-info initialization and reporting for i915 platforms, subplatforms, IP versions, and selected capability adjustments.
- Important symbols: `intel_platform_name()`, `intel_device_info_print()`, `intel_device_info_runtime_init_early()`, `intel_device_info_runtime_init()`, `intel_device_info_driver_create()`, plus helpers `intel_device_info_subplatform_init()` and `intel_ipver_early_init()`.
- Dependencies/configuration: depends on PCI device IDs, runtime/platform macros, GMD register access through direct PCI BAR mapping, stepping info, and VT-d runtime checks.
- Integration role: bridges static match tables and runtime-discovered facts. It populates `intel_runtime_info`, platform masks, IP version/release, and adjusts features such as `ppgtt_type`.
- Risks: early IP-version reads happen before normal MMIO setup and rely on BAR0 direct mapping; subplatform masking must stay in sync with enum definitions; Meteor Lake has an explicit zero-version workaround.
- Study notes: separate “driver create” static copy, “runtime init early” pre-MMIO probing, and later “runtime init” adjustments. That staging matters.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.h`
- Purpose: core type definitions for Intel platform IDs, subplatform bits, runtime info, static device info, and driver capability printing APIs.
- Important symbols: `enum intel_platform`, subplatform bit macros, `enum intel_ppgtt_type`, `struct intel_runtime_info`, `struct intel_device_info`, `DEV_INFO_FOR_EACH_FLAG`.
- Dependencies/configuration: includes uAPI DRM constants, stepping and GT context/engine types, and GEM object types.
- Integration role: shared schema used throughout i915 for platform detection, capability checks, and runtime/static device metadata.
- Risks: the subplatform namespace is shared per parent platform, so mask interpretation is contextual; `DEV_INFO_FOR_EACH_FLAG` affects printing and struct layout simultaneously.
- Study notes: distinguish immutable per-SKU info (`intel_device_info`) from mutable/discovered runtime info (`intel_runtime_info`).

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.c`
- Purpose: host-side integration for Intel GVT-g virtualization support, including device registration, deferred ops binding, initial hardware-state snapshotting, and exported symbols.
- Important symbols: `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`, `intel_gvt_set_ops()` / `intel_gvt_clear_ops()`, and helpers `save_initial_hw_state()` / `intel_gvt_init_device()`.
- Dependencies/configuration: uses global device list plus mutex, optional runtime enable via `params.enable_gvt`, MMIO table iteration, PCI config reads, and many exported i915/GEM/request helpers under namespace `"I915_GVT"`.
- Integration role: makes i915 act as a host service provider for an external GVT module via `intel_vgpu_ops`.
- Risks: global mutable `intel_gvt_ops` means init ordering matters; unsupported devices or GuC submission disable the feature; saved MMIO/config snapshots are large allocations and must be cleaned on all failures.
- Study notes: the code is structured so the base driver can exist without GVT loaded, then later bind ops and initialize already-registered devices.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.h`
- Purpose: GVT public interface with CONFIG-gated real APIs or inert stubs.
- Important symbols: `struct intel_gvt_mmio_table_iter`, `struct intel_vgpu_ops`, `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`, `intel_gvt_iterate_mmio_table()`, `intel_gvt_set_ops()`, `intel_gvt_clear_ops()`.
- Dependencies/configuration: behavior is gated by `CONFIG_DRM_I915_GVT`.
- Integration role: allows main i915 code to call GVT hooks unconditionally while compiling out implementation when unsupported.
- Risks: the stubbed `struct intel_gvt_mmio_table_iter {}` means users must respect config guards if they need fields.
- Study notes: typical Linux pattern: real ABI under config, no-op inline stubs otherwise.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt_mmio_table.c`
- Purpose: enumerates the MMIO register regions that GVT snapshots/tracks for supported platforms.
- Important symbols: iterator helpers `MMIO_F`, `MMIO_D`, `MMIO_RING_*`; platform-specific walkers `iterate_generic_mmio()`, `iterate_bdw_only_mmio()`, `iterate_bdw_plus_mmio()`, `iterate_pre_skl_mmio()`, `iterate_skl_plus_mmio()`, `iterate_bxt_mmio()`; top-level `intel_gvt_iterate_mmio_table()`.
- Dependencies/configuration: massive dependency on display/GT register-definition headers and platform macros; callback-based consumer defined by `intel_gvt_mmio_table_iter`.
- Integration role: single source of truth for which MMIO addresses are included in initial-state save and tracking for GVT host support.
- Risks: register coverage is hand-maintained and platform-conditional; missing or wrong offsets can break virtualization state fidelity. The file assumes callbacks can handle large sequential regions.
- Study notes: read this as a declarative register inventory. The branching in `intel_gvt_iterate_mmio_table()` mirrors the supported-platform set in `intel_gvt.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_mchbar_regs.h`
- Purpose: register definitions for the MCHBAR mirror and related memory-controller/chipset registers visible to i915.
- Important symbols: mirror bases (`MCHBAR_MIRROR_BASE*`), stolen-memory registers, DRAM config registers (`MAD_DIMM_*`, `SKL_MAD_*`, `BXT_D_CR_DRP0_DUNIT`), package power/temperature registers, GT perf status, and many field masks.
- Dependencies/configuration: pure register-definition header built on `i915_reg_defs.h`.
- Integration role: shared constants for low-level platform probing, memory sizing, power/frequency reading, and GVT MMIO iteration.
- Risks: these definitions encode generation-specific layouts; misuse across platforms can read nonsense. Comments note Haswell mirror write limitations.
- Study notes: group the content by theme: stolen-memory discovery, DRAM topology, package power/thermal telemetry, and GT perf state.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_memory_region.c`
- Purpose: creates, probes, tests, looks up, debugs, and destroys i915 memory-region abstractions across system/local/stolen memory.
- Important symbols: `intel_memory_region_create()`, `intel_memory_regions_hw_probe()`, `intel_memory_regions_driver_release()`, `intel_memory_region_lookup()`, `intel_memory_region_by_type()`, `intel_memory_region_reserve()`, and the optional I/O-backed memory tests `iomemtest()` / `iopagetest()`.
- Dependencies/configuration: relies on per-region setup helpers (`i915_gem_ttm_system_setup`, `i915_gem_shmem_setup`, stolen-memory setup helpers), TTM buddy reservation, GEM flush helpers, debug/memtest params, and region resource descriptors.
- Integration role: central registry for memory backends exposed to GEM objects and placement code.
- Risks: memtest writes directly through ioremap WC and can fault if the region is misdescribed; hw probe partially initializes multiple region types and must unwind correctly on failure; some regions are optional and stored into `i915->mm.stolen_region`.
- Study notes: the region model separates addressable allocation range (`region`) from optional CPU-I/O mapping range (`io`). Probe flow is per-region-id rather than per-`intel_memory_type`.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_memory_region.h`
- Purpose: API and data model for memory regions.
- Important symbols: `enum intel_memory_type`, `enum intel_region_id`, `struct intel_memory_region_ops`, `struct intel_memory_region`, region iteration macro `for_each_memory_region`, and APIs for create/destroy/probe/debug/avail/reserve/lookup.
- Dependencies/configuration: uses Linux resources, mutexes, io-mapping, DRM MM, and uAPI memory classes.
- Integration role: gives GEM and TTM code a uniform abstraction for system, local, stolen, and mock memory pools.
- Risks: `region_private` and `private` regions are opaque conventions rather than typed wrappers; callers must respect whether a region is range-manager backed and whether `io` is valid.
- Study notes: `uabi_name` and `(type, instance)` map directly to user-visible memory-class concepts, while `id` is the internal slot.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pci_config.h`
- Purpose: PCI config-space offsets, BAR indices, and bitfields used by i915 across older and newer generations.
- Important symbols: BAR selectors (`GEN*_MMADR_BAR`, `GEN12_LMEM_BAR`), `intel_mmio_bar()`, MCHBAR offsets, reset bits (`I915_GDRST`), chipset clock config registers (`HPLLCC`, `GCFGC`, etc.), ACPI/SCI/backlight-related fields.
- Dependencies/configuration: header-only definitions.
- Integration role: supports early MMIO mapping, chipset probing, clock interpretation, reset handling, and legacy display/platform setup.
- Risks: many offsets are generation-specific and overloaded across products; wrong BAR selection or mask use would break early probing badly.
- Study notes: `intel_mmio_bar()` encodes the high-level BAR-layout split: gen2, gen3, and gen4+.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.c`
- Purpose: mailbox-based PCODE communication layer for reads, writes, requests, and dGPU initialization waits.
- Important symbols: `snb_pcode_read()`, `snb_pcode_write_timeout()`, `skl_pcode_request()`, `intel_pcode_init()`, parameterized helpers `snb_pcode_read_p()` / `_write_p()`, and the display-facing interface `i915_display_pcode_interface`.
- Dependencies/configuration: uses uncore forcewake-light register access, `sb_lock`, mailbox register defs, wait utilities from `i915_wait_util.h`, runtime PM wrappers, and generation-specific mailbox status decoding.
- Integration role: shared transport for GT/display subsystems that need firmware-mediated commands or status.
- Risks: mailbox access is serialized and timeout-sensitive; request logic retries aggressively and changes behavior under preemption disable; status decoding differs between gen6 and later.
- Study notes: the code separates raw mailbox transaction (`__snb_pcode_rw`) from higher-level request/ack protocols (`skl_pcode_request`). `intel_pcode_init()` is specifically for dGFX bring-up readiness.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.h`
- Purpose: declaration header for PCODE mailbox helpers and exported display interface.
- Important symbols: `snb_pcode_read`, `snb_pcode_write_timeout`, macro `snb_pcode_write`, `skl_pcode_request`, `intel_pcode_init`, parameterized helpers, and `i915_display_pcode_interface`.
- Dependencies/configuration: lightweight, only basic types and forward declarations.
- Integration role: public contract for callers that need synchronous mailbox ops without touching implementation details.
- Risks: the write macro hardcodes a 1 ms timeout, so callers needing longer timeouts must use the full function.
- Study notes: the “snb” prefix persists even though later generations reuse the interface.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_region_ttm.c`
- Purpose: bridges i915 memory regions to TTM resource managers and converts TTM allocations into refcounted SG tables.
- Important symbols: `intel_region_ttm_device_init/fini()`, `intel_region_to_ttm_type()`, `intel_region_ttm_init/fini()`, `intel_region_ttm_resource_to_rsgt()`, and selftest-only `intel_region_ttm_resource_alloc()`.
- Dependencies/configuration: depends on TTM device/range manager APIs, i915 buddy manager wrappers, GEM free-object flushing, region metadata, and SG helpers.
- Integration role: provides the allocator backend for LMEM/system/mock regions that use TTM, including cleanup and standalone selftest allocation paths.
- Risks: teardown is intentionally conservative; if objects still reference the region after retries, the region is leaked rather than freed to avoid UAF. Mapping memory types into `TTM_PL_PRIV + instance` assumes bounded instance counts.
- Study notes: distinguish “device init” for the global TTM device from “region init” for per-region managers. The SG conversion path differs for range-manager vs buddy-manager backing.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_region_ttm.h`
- Purpose: declarations for TTM-region integration helpers.
- Important symbols: TTM device/region init/fini APIs, `intel_region_ttm_resource_to_rsgt()`, `intel_region_ttm_resource_free()`, `intel_region_to_ttm_type()`, and selftest-only `intel_region_ttm_resource_alloc()`.
- Dependencies/configuration: forward declarations for region, TTM resource/device funcs, and selftest gating via `i915_selftest.h`.
- Integration role: public surface for region setup code and selftests using TTM-backed regions.
- Risks: callers need to understand whether returned resources are standalone test allocations or normal TTM-managed placements.
- Study notes: this header is intentionally thin; most policy lives in `intel_region_ttm.c`.
