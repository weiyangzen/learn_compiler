# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt.h`
- Purpose: GVT public interface with CONFIG-gated real APIs or inert stubs.
- Important symbols: `struct intel_gvt_mmio_table_iter`, `struct intel_vgpu_ops`, `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`, `intel_gvt_iterate_mmio_table()`, `intel_gvt_set_ops()`, `intel_gvt_clear_ops()`.
- Dependencies/configuration: behavior is gated by `CONFIG_DRM_I915_GVT`.
- Integration role: allows main i915 code to call GVT hooks unconditionally while compiling out implementation when unsupported.
- Risks: the stubbed `struct intel_gvt_mmio_table_iter {}` means users must respect config guards if they need fields.
- Study notes: typical Linux pattern: real ABI under config, no-op inline stubs otherwise.
