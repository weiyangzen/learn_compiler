## `sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.c`
Purpose: implements i915 `hwmon` exposure for dGPU telemetry and controls, including temperature, voltage, power limits, energy counters, current limit, and fan RPM via sysfs/hwmon callbacks. Key symbols: `struct i915_hwmon`, `struct hwm_drvdata`, `hwm_*_read/write/is_visible()`, `i915_hwmon_register()/unregister()`, and reset helpers `i915_hwmon_power_max_disable()/restore()`. Dependencies/integration: heavily uses `intel_uncore` MMIO/PCODE access plus runtime PM; binds one device-wide hwmon node and optional per-GT energy nodes. Risks/study notes: overflow handling for `energy_status_*` is explicit and lock-protected; PL1 writes coordinate with GuC reset via waitqueue; visibility is platform/register driven, so register validity and DG1/DG2 gating are central to understanding behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.h`
Purpose: public interface for hwmon registration and temporary PL1 disable/restore during reset flows. Important configuration: all functions become no-op inline stubs when `CONFIG_HWMON` is unreachable. Integration role: lets the broader driver call hwmon hooks unconditionally without sprinkling `#ifdef`s. Study note: the header exposes only lifecycle/control entry points, not the telemetry internals.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_initial_plane.c`
Purpose: reconstructs the firmware-programmed initial scanout plane into a GEM/VMA-backed framebuffer so DRM can inherit boot graphics. Key symbols: `initial_plane_phys()`, `initial_plane_vma()`, `i915_alloc_initial_plane_obj()`, `i915_initial_plane_setup()`, and exported `i915_display_initial_plane_interface`. Dependencies/integration: reads GGTT PTEs, chooses a memory region (`LMEM`, stolen-local, or stolen-system), preallocates a GEM object at the discovered physical offset, then pins/binds it for display takeover. Risks/study notes: correctness depends on firmware plane programming, GGTT PTE locality, tiling compatibility, and avoiding overlap when rebinding to low GGTT space; failure paths intentionally discard the initial FB rather than forcing fragile reuse.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_initial_plane.h`
Purpose: exposes the `intel_display_initial_plane_interface` instance implemented in `i915_initial_plane.c`. Integration role: display code can plug i915’s initial-plane logic through a narrow interface. Study note: no policy lives here; it is purely an interface declaration.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ioc32.c`
Purpose: provides 32-bit compat ioctl handling for i915 on 64-bit kernels. Key symbols: compat struct `drm_i915_getparam32`, `compat_i915_getparam()`, `i915_compat_ioctls[]`, and dispatcher `i915_ioc32_compat_ioctl()`. Dependencies/integration: translates the historical `GETPARAM` ABI mistake where userspace expects a 32-bit pointer field, then forwards into normal DRM ioctl paths. Risks/study notes: compat coverage is sparse by design; unsupported commands fall back to generic DRM compat/native handling, so ABI correctness hinges on this one special-case translation.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ioc32.h`
Purpose: declares the compat ioctl entry point when `CONFIG_COMPAT` is enabled, otherwise aliases it to `NULL`. Integration role: lets file-ops wiring compile on all configs. Study note: the `NULL` macro approach means callers typically install the function pointer conditionally via struct initialization.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ioctl.c`
Purpose: houses small standalone ioctls, currently only safe register reads. Key symbols: `struct reg_whitelist`, `reg_read_whitelist[]`, and `i915_reg_read_ioctl()`. Dependencies/integration: validates requested offsets against a generation-bounded whitelist, acquires runtime PM, then performs size-appropriate `intel_uncore_read*()` access including the 8-byte workaround path. Risks/study notes: the whitelist is the security boundary; offset alignment and allowed sizes are checked aggressively, so extending this file means thinking about MMIO exposure rather than generic ioctl plumbing.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ioctl.h`
Purpose: declares `i915_reg_read_ioctl()`. Integration role: shared prototype for ioctl table registration elsewhere in the driver. Study note: intentionally tiny; the policy lives entirely in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_iosf_mbi.h`
Purpose: normalizes optional IOSF/MBI support behind either real x86 declarations or cross-arch stubs. Important configuration: `CONFIG_IOSF_MBI` selects inclusion of `<asm/iosf_mbi.h>`; otherwise notifier APIs and punit acquire/release become harmless stubs. Integration role: keeps i915 code portable across non-x86 builds. Risk/study note: stubbed success returns can hide missing platform functionality unless callers separately gate behavior by platform/config.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_irq.c`
Purpose: central interrupt implementation across many Intel GPU generations, covering init/reset/postinstall, top-half handlers, suspend/resume, and a few related work items like Ivybridge L3 parity reporting. Key symbols: per-platform handlers (`i915_irq_handler`, `i965_irq_handler`, `ilk_irq_handler`, `gen8_irq_handler`, `gen11_irq_handler`, `dg1_irq_handler`, etc.), `intel_irq_install()/uninstall()`, `intel_irq_suspend()/resume()`, helper reset/init routines for gen2 error/IRQ blocks, and exported `i915_display_irq_interface`. Dependencies/integration: glues uncore MMIO, GT IRQ handling, display IRQ handling, runtime PM assertions, request_irq/free_irq, and PMU interrupt accounting; platform selection is done by `intel_irq_handler()/reset()/postinstall()`. Risks/study notes: race avoidance is the main theme, especially master-interrupt disable/ack/re-enable sequencing and edge-trigger quirks; understanding this file requires tracking per-generation register topology and which sub-handlers own GT, display, PM, hotplug, and error bits.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_irq.h`
Purpose: public IRQ API and shared helper declarations. Important symbols: lifecycle functions, RPS/GT helper prototypes, gen2 error/IRQ helpers, `intel_irqs_enabled()`, and exported `i915_display_irq_interface`. Integration role: connects the rest of i915 and display code to irq services without exposing implementation details. Study note: the header’s surface area shows which IRQ helpers are reused outside `i915_irq.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_jiffies.h`
Purpose: tiny timeout helper wrapping `msecs_to_jiffies()`. Key symbol: `msecs_to_jiffies_timeout()` returns `min(MAX_JIFFY_OFFSET, j + 1)`. Integration role: ensures nonzero timeout rounding by biasing upward one tick. Risk/study note: this is about timeout semantics, not raw duration conversion.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_list_util.h`
Purpose: local list helpers not provided by generic list APIs. Key symbols: `__list_del_many()` for relinking a list head to a new first element, and `list_is_last_rcu()` using `READ_ONCE()`. Dependencies/integration: built on `<linux/list.h>` plus rwonce primitives for lockless/RCU-sensitive access. Risks/study notes: these helpers assume callers already preserve list invariants; `__list_del_many()` is low-level and easy to misuse if `first`/`head` are not from the same list state.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.c`
Purpose: accelerated memcpy-from-write-combined memory using SSE4.1 `movntdqa`. Key symbols: static key `has_movntdqa`, aligned path `__memcpy_ntdqa()`, unaligned path `__memcpy_ntdqu()`, public `i915_memcpy_from_wc()`, `i915_unaligned_memcpy_from_wc()`, and `i915_memcpy_init_early()`. Dependencies/integration: uses kernel FPU sections, static CPU feature checks, and intentionally disables the optimization under hypervisors lacking VEX emulation. Risks/study notes: alignment and read-past-end assumptions are explicit ABI/precondition constraints; misuse returns false or hits debug assertions rather than silently fixing alignment.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.h`
Purpose: declares accelerated WC copy APIs and exposes convenience macros for capability/precondition testing. Important symbols: `i915_can_memcpy_from_wc()` and `i915_has_memcpy_from_wc()` abuse the zero-length call contract for cheap checks. Integration role: lets hot paths branch before attempting expensive fallback logic. Study note: the macros only validate low alignment bits/capability, not actual mapping safety.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.c`
Purpose: parses and exposes the `i915.mitigations` module parameter controlling security workarounds, currently only residual register clearing. Key symbols: `mitigations` bitmask, `names[]`, `i915_mitigate_clear_residuals()`, parser `mitigations_set()`, formatter `mitigations_get()`, and `module_param_cb_unsafe()`. Dependencies/integration: standalone module-parameter plumbing consumed elsewhere through the boolean query API. Risks/study notes: parser accepts `auto`, `off`, `!name`, and `noname`; unknown tokens hard-fail, and the “auto” state is represented by leaving high bits set in `~0UL`, so formatting logic depends on that encoding.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.h`
Purpose: exports the single mitigation query `i915_mitigate_clear_residuals()`. Integration role: consumers ask for a specific mitigation, not raw bitmasks. Study note: this keeps policy parsing private to the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mm.c`
Purpose: utilities for mapping IO-backed memory into userspace VMAs, either from linear PFNs or scatter-gather tables. Key symbols: `struct remap_pfn`, page walkers `remap_pfn()`/`remap_sg()`, `remap_io_mapping()`, and `remap_io_sg()`. Dependencies/integration: relies on `apply_to_page_range()`, special PTEs (`pte_mkspecial`), sg iteration helpers, and expected VMA flags `VM_PFNMAP|VM_DONTEXPAND|VM_DONTDUMP`. Risks/study notes: callers must prevalidate mappings and hold the right mm semaphore; unwind on partial failure uses `zap_special_vma_range()`, so accounting of inserted PFNs/pages matters.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mm.h`
Purpose: declares the IO remap helpers and provides a non-x86 fallback stub for `remap_io_mapping()`. Important configuration: `CONFIG_X86` controls whether the real PFN remapper exists. Integration role: abstract mapping helpers for GEM mmap paths or similar userspace aperture exports. Risk/study note: the stub warns and returns success-like `0`, so non-x86 callers must already be architecture-gated.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mmio_range.c`
Purpose: trivial helper to test whether an MMIO address belongs to any range in a sentinel-terminated table. Key symbol: `i915_mmio_range_table_contains()`. Integration role: shared utility for register-range allowlists or special MMIO tables. Study note: termination relies on a `{0,0}` entry, so zero cannot represent a real range start/end pair in these tables.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mmio_range.h`
Purpose: defines `struct i915_mmio_range` and the containment helper prototype. Integration role: shared lightweight type for range tables such as shadow/MCR/etc. Study note: the comment documents intended use but the code itself is generic.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_module.c`
Purpose: module init/exit orchestration for i915 subsystem pieces and PCI registration. Key symbols: `i915_check_nomodeset()`, ordered `init_funcs[]`, `i915_init()`, `i915_exit()`, and `init_progress`. Dependencies/integration: sequences various submodule init/exit hooks, selftests, PCI driver registration, and perf sysctl registration, with rollback on failure. Risks/study notes: init ordering is part of the ABI of bring-up; positive-return “early success” is reserved for init functions without teardown, so adding new entries requires careful error semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_overlay.c`
Purpose: implements legacy overlay plane control through command streamer requests, frontbuffer tracking, and register backing storage. Key symbols: `struct i915_overlay`, request helper `alloc_request()`, state transitions `i915_overlay_on()/continue()/off()`, old-frame release helpers, fb pin/lookup helpers, setup/cleanup, and exported `i915_display_overlay_interface`. Dependencies/integration: uses RCS command emission (`MI_OVERLAY_*`), `i915_active` completion tracking, frontbuffer invalidation/flip, GGTT-mappable register storage, and some i830-specific clock-gating workarounds. Risks/study notes: correctness depends on asynchronous flip retirement and careful ownership of `vma`/`old_vma`; interrupt recovery and “wait for overlay flip” flows are forward-progress sensitive.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_overlay.h`
Purpose: declares the overlay interface object exported to display code. Integration role: keeps legacy overlay functionality behind a display-parent interface. Study note: no local types are exposed, only the vtable instance.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_panic.c`
Purpose: adapts i915 GEM panic-buffer support to the display panic interface. Key symbols: `intel_panic_alloc()`, `intel_panic_setup()`, `intel_panic_finish()`, and exported `i915_display_panic_interface`. Dependencies/integration: wraps `i915_gem_object_*panic*` helpers and extracts the framebuffer GEM object plus `panic_tiling` from `intel_framebuffer`. Study note: this file is intentionally thin glue; the real panic-safe memory handling lives in GEM code not shown here.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_panic.h`
Purpose: exports the `intel_display_panic_interface` instance. Integration role: lets display/panic code call into i915-specific panic buffer setup. Study note: header is interface-only.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_params.c`
Purpose: defines i915 module parameters, their sysfs exposure, and helpers to print/copy/free parameter structs. Key symbols: `i915_modparams`, `i915_param_named*` macros, numerous `module_param*` declarations, `_param_print()` generic printer family, `i915_params_dump()`, `i915_params_copy()`, and `i915_params_free()`. Dependencies/integration: driven by the `I915_PARAMS_FOR_EACH` macro list from the header, plus dynamic debug classmap setup and driver-wide consumption of `i915_modparams`. Risks/study notes: string params require deep-copy/free handling; permissions and “unsafe” annotations encode runtime mutability policy, and comments explicitly steer mutable tuning toward debugfs rather than sysfs.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_params.h`
Purpose: central schema for i915 module parameters. Key symbols: GuC bit definitions, `I915_PARAMS_FOR_EACH(param)` master list, `struct i915_params`, global `i915_modparams`, and dump/copy/free prototypes. Integration role: the macro list is the single source of truth reused to define defaults, structure layout, printers, and duplication/free logic. Study note: adding a parameter here has cross-file effects by design; note the comment about keeping bools at the end to avoid holes.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pci.c`
Purpose: defines device-info tables, PCI ID matching, probe/remove/shutdown logic, resource validation, and driver registration for i915. Key symbols: extensive `intel_device_info` initializers/macros per platform/gen, `pciidlist[]`, `device_id_in_list()` plus `id_forced()/id_blocked()`, `i915_pci_probe()`, `i915_pci_remove()`, and register/unregister wrappers. Dependencies/integration: bridges Linux PCI core to i915 driver bring-up, applies `force_probe` policy, checks MMIO BAR validity, respects display-driver probe deferral, and runs live/perf selftests after probe. Risks/study notes: table ordering is significant for correct match specificity; platform feature macros encode much of the hardware contract for the rest of the driver, so this file is a major source of architectural capabilities and quirks.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pci.h`
Purpose: declares PCI driver registration helpers and a BAR/resource validation utility. Integration role: small public surface for module init and other PCI-aware code. Study note: most PCI policy remains private to `i915_pci.c`; this header exposes only lifecycle and generic validation.
