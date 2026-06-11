# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/Makefile

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/Makefile`
- Purpose: build manifest for the GVT/kvmgt virtualization subset under `CONFIG_DRM_I915_GVT`.
- Important symbols/config: `kvmgt-$(CONFIG_DRM_I915_GVT) += ...` lists all GVT objects, including resource management, MMIO/config emulation, scheduler, display, dma-buf export, firmware, and tracing pieces.
- Dependencies/integration: ties the subsystem into Kbuild and shows that this directory builds as a cohesive virtualization component rather than isolated helpers.
- Risks/study notes: file ordering reflects linkage composition only; no per-file conditional granularity is visible here.
