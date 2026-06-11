# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.c`
- Purpose: wrapper layer over `display->parent` function-pointer interfaces, translating display-driver-specific call sites into a uniform local API.
- Important symbols: grouped wrappers for `dpt`, `frontbuffer`, `hdcp`, `irq`, `overlay`, `panic`, `pc8`, `pcode`, `rps`, `stolen`, `vma`, and generic feature queries.
- Dependencies: `drm/intel/display_parent_interface.h`, `intel_display_core.h`, and the existence of populated `display->parent` subinterfaces.
- Integration role: decouples display code from the exact parent object layout and lets submodules call `intel_parent_*()` rather than dereferencing nested function tables directly.
- Risks: several wrappers assume subinterfaces exist; some guard with `drm_WARN_ON_ONCE`, others do not, so missing parent plumbing can become NULL-deref territory if contracts are violated.
- Study notes: mostly mechanical, but important architecturally: overlay and stolen-memory code in this subset rely heavily on these wrappers.
