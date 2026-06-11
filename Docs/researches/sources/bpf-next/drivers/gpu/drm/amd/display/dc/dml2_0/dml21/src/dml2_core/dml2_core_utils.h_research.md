# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_utils.h`
- Purpose: declarations for the core utility layer.
- Important symbols: prototypes for the format predicates, logging helpers, clock-table helpers, phantom expansion, encoder/link helpers, and frame-time calculation.
- Dependencies: includes `dml2_internal_shared_types.h`, `dml2_debug.h`, and `lib_float_math.h`.
- Integration role: shared helper surface for core, PMO, and DPMM code.
- Risks/study notes: exposes many predicates that encode hardware policy; these are worth tracing before changing any format/link handling.
