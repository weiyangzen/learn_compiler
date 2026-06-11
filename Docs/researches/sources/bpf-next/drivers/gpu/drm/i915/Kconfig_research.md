# Research: sources/bpf-next/drivers/gpu/drm/i915/Kconfig

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/Kconfig`
- Purpose: main Kconfig for Intel i915, declaring dependencies, selected helper subsystems, debug/profile menus, and optional features like GVT, PXP, and DP tunnel.
- Important symbols/config: strong dependency set on x86/PCI/non-RT; `DRM_I915_FORCE_PROBE` configures default force-probe module parameter; debug options are split into `Kconfig.debug` and `Kconfig.profile`.
- Dependencies: broad kernel graphics, ACPI, memory-management, sync, TTM, and auxiliary-bus subsystems.
- Integration role: compile-time feature matrix for a large monolithic DRM driver.
- Risks/study notes: many selects pull in significant infrastructure; force-probe can taint the kernel and intentionally override normal PCI support gating.
