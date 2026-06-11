# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.c`
- Purpose: host-side integration for Intel GVT-g virtualization support, including device registration, deferred ops binding, initial hardware-state snapshotting, and exported symbols.
- Important symbols: `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`, `intel_gvt_set_ops()` / `intel_gvt_clear_ops()`, and helpers `save_initial_hw_state()` / `intel_gvt_init_device()`.
- Dependencies/configuration: uses global device list plus mutex, optional runtime enable via `params.enable_gvt`, MMIO table iteration, PCI config reads, and many exported i915/GEM/request helpers under namespace `"I915_GVT"`.
- Integration role: makes i915 act as a host service provider for an external GVT module via `intel_vgpu_ops`.
- Risks: global mutable `intel_gvt_ops` means init ordering matters; unsupported devices or GuC submission disable the feature; saved MMIO/config snapshots are large allocations and must be cleaned on all failures.
- Study notes: the code is structured so the base driver can exist without GVT loaded, then later bind ops and initialize already-registered devices.
