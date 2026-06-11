# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.c`
- Purpose: provides small environment queries about virtualization and IOMMU/VT-d status for display code.
- Important details: `intel_display_run_as_guest()` is x86-only and returns true for non-native hypervisors, while `intel_display_vtd_active()` first checks `device_iommu_mapped()` and otherwise assumes VT-d-like protection when running as a guest. Risks/study notes: non-x86 always reports “not guest,” and the guest fallback is a policy assumption rather than a hardware proof.
