# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.h`
- Purpose: public type and API definition for GSC state owned by an `intel_gt`.
- Important symbols/configuration: `INTEL_GSC_NUM_INTERFACES`, `GSC_IRQ_INTF(_x)` bit mapping, `struct intel_gsc` and nested `intel_gsc_intf` fields (`adev`, `gem_obj`, `irq`, `id`), plus init/fini/IRQ-handler declarations.
- Dependencies: basic types and forward declarations for `drm_i915_private`, `intel_gt`, and `mei_aux_device`.
- Integration role: gives GT code a compact embedded state container for two GSC interfaces and the external lifecycle functions used by init/teardown/IRQ code.
- Risks: `GSC_IRQ_INTF` uses descending bits 15 and 14 by design; interrupt code must match that exact encoding.
- Study notes: the header documents ownership well: each interface may have an aux device, optional GEM object, and an IRQ, with `-1` meaning no IRQ.
