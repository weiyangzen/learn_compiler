# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.h`
- Purpose: exported scaler API for atomic check/commit, panel fitting, CASF, config readout, and prefill/bounds helpers.
- Important symbols/configuration: declarations cover scaler staging, assignment, programming, disable/readback, mode validation, ECC masking on ADL, and max-scale/prefill queries.
- Dependencies: forward-declares display, atomic, crtc, plane, dsb, and output-format types.
- Integration role: exposes the scaler subsystem to the rest of the display pipeline.
- Risks: the header includes both core lifecycle APIs and heuristic helpers (prefill/max-scale), so callers need to know whether they are operating before or after scaler allocation.
- Study notes: the function naming is consistent: `update_` stages requests, `setup_`/`program_` binds hardware, `get_config` reads back, and the `prefill_`/`max_` helpers support timing and validation logic.
