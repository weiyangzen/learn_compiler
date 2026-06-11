# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.h

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.h`
- Purpose: shared Intel uC container and operations interface.
- Important types: `struct intel_uc_ops` declares optional lifecycle hooks; `struct intel_uc` embeds `gsc`, `guc`, `huc`, cached failed-load log, and reset/firmware-table flags.
- Important helpers: generated state checkers (`intel_uc_supports_*`, `wants_*`, `uses_*`) for GuC, HuC, submission, SLPC, RC, and GSC uC; thin wrappers dispatch ops hooks (`intel_uc_init_hw()`, `intel_uc_fini()`, etc.).
- Dependencies: aggregates multiple subsystem headers and `i915_params.h`.
- Integration role: common umbrella abstraction used by GT/driver code to interact with all microcontroller-backed features uniformly.
- Risks/study note: “wanted” vs “used” is semantically important and intentionally distinct; many policy decisions in `intel_uc.c` depend on that separation.
