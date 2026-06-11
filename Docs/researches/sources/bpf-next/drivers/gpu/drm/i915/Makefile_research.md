# Research: sources/bpf-next/drivers/gpu/drm/i915/Makefile

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/Makefile`
- Purpose: massive build manifest for i915, defining compiler flags, object groupings, feature-conditional source inclusion, and header/kernel-doc test machinery.
- Important symbols/config: `subdir-ccflags-y += -DI915` supports display code sharing; object groups are organized into core, GT, GEM, display, GuC/GSC, PXP, selftests, and GVT; `CONFIG_DRM_I915_WERROR` also enables generated header tests.
- Dependencies: many Kconfig conditionals such as `CONFIG_DEBUG_FS`, `CONFIG_ACPI`, `CONFIG_HWMON`, `CONFIG_DRM_I915_DP_TUNNEL`, `CONFIG_DRM_I915_SELFTEST`.
- Integration role: authoritative map of i915 subsystem composition and optional feature boundaries.
- Risks/study notes: sorted lists are explicitly required; header-test generation shells out to `find`, so additions/removals affect CI-like behavior when WERROR is enabled.
