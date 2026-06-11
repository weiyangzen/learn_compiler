# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu.h`
- Purpose: public SSEU constants, types, inline helpers, and function declarations.
- Important symbols/configuration: topology limits (`GEN_MAX_HSW_SLICES`, `GEN_MAX_SS_PER_HSW_SLICE`, `I915_MAX_SS_FUSE_BITS`, `GEN_MAX_EUS_PER_SS`), `intel_sseu_ss_mask_t`, `struct sseu_dev_info`, `struct intel_sseu`, and helpers like `intel_sseu_has_subslice()` and `intel_sseu_find_first_xehp_dss()`.
- ABI-relevant detail: `GEN_SS_MASK_SIZE`, `GEN_SSEU_STRIDE()`, and EU/subslice stride macros define userspace copy layout used by topology query ioctls.
- Dependencies: `i915_gem.h` for warning macros and kernel bit helpers.
- Integration role: shared contract for topology discovery, request policy, debugfs, and userspace export.
- Risks/study notes: `intel_sseu_from_device_info()` only uses `hsw[0]` subslice mask, so it reflects the traditional per-context request format, not full XeHP DSS richness.
