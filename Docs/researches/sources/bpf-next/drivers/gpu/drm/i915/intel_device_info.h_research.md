# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.h`
- Purpose: core type definitions for Intel platform IDs, subplatform bits, runtime info, static device info, and driver capability printing APIs.
- Important symbols: `enum intel_platform`, subplatform bit macros, `enum intel_ppgtt_type`, `struct intel_runtime_info`, `struct intel_device_info`, `DEV_INFO_FOR_EACH_FLAG`.
- Dependencies/configuration: includes uAPI DRM constants, stepping and GT context/engine types, and GEM object types.
- Integration role: shared schema used throughout i915 for platform detection, capability checks, and runtime/static device metadata.
- Risks: the subplatform namespace is shared per parent platform, so mask interpretation is contextual; `DEV_INFO_FOR_EACH_FLAG` affects printing and struct layout simultaneously.
- Study notes: distinguish immutable per-SKU info (`intel_device_info`) from mutable/discovered runtime info (`intel_runtime_info`).
