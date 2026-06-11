# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_wopcm.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_wopcm.h`
- Purpose: WOPCM state definition and accessor declarations.
- Important symbols: `struct intel_wopcm { size; guc.base; guc.size; }`, inline getters `intel_wopcm_guc_base()` and `intel_wopcm_guc_size()`, plus `intel_wopcm_init_early()` and `intel_wopcm_init()`.
- Dependencies: basic integer types only.
- Integration role: shared container for GT firmware/WOPCM setup state.
- Risks/study notes: getters intentionally return zero when GuC is absent or unused only insofar as init leaves the fields zero; that behavior is by convention, not enforced in the accessors.
