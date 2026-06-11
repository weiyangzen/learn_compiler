# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_driver.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_driver.c`
Purpose and integration: top-level DRM/i915 driver orchestration. It builds the probe/remove/suspend/resume lifecycle across software-only init (`i915_driver_early_probe()`), MMIO bring-up (`i915_driver_mmio_probe()`), hardware init (`i915_driver_hw_probe()`), userspace registration (`i915_driver_register()`), and symmetric teardown. It also defines the exported `drm_driver`, file ops, ioctl table, PM callbacks, switcheroo hooks, and the display parent interface that connects display code back into i915 GEM/GT/HDCP/PXP/DSB services.

Important symbols/config: `i915_workqueues_init()` creates ordered and unordered per-device workqueues; `intel_detect_preproduction_hw()` taints early stepping hardware; `sanitize_gpu()` resets engines before reuse; `i915_set_dma_info()` programs DMA/coherent masks with platform quirks; `i915_pcode_init()` and `i915_enable_g8()` handle PCODE setup; `i915_ioctls[]` is the uAPI dispatch surface; `i915_pm_ops` wires system/runtime PM; `i915_drm_driver` enables GEM/render/modeset/atomic/syncobj features. Dependencies span DRM core, PCI/ACPI/PM, display submodules, GT/GEM/uncore/PXP/GVT/vGPU, and sysfs/debugfs/hwmon.

Risks and study notes: ordering is the main hazard. Error paths unwind partially initialized subsystems across GT, display, GEM, GGTT, opregion, MSI, and runtime PM; mistakes here can leak resources or leave hardware active. Suspend/resume paths are split into prepare/suspend/late/noirq/early/complete and differ again for runtime PM and switcheroo, so state assumptions are subtle. Many feature gates are platform macros from `i915_drv.h`; when reading behavior, always track `GRAPHICS_VER()`, `HAS_*`, and `intel_vgpu_*` checks.
