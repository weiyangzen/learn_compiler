# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.c`
- Purpose: PMO policy/optimization backend for DCN3-style flows, covering initialization, Vmin optimization, DCC/mcache optimization, and p-state support search via reserved-vblank candidates and latency-state iteration.
- Important symbols: `pmo_dcn3_initialize`, `pmo_dcn3_init_for_vmin`, `pmo_dcn3_optimize_for_vmin`, `pmo_dcn3_optimize_dcc_mcache`, `pmo_dcn3_init_for_pstate_support`, `pmo_dcn3_test_for_pstate_support`, `pmo_dcn3_optimize_for_pstate_support`.
- Dependencies: consumes display config, mode-support results, SoC PM parameters, PMO options, and PMO scratch state. Uses timing equality checks, pipe-count limits, ODM/MPC override fields, and reserved-vblank per-plane overrides.
- Integration role: this is the policy engine that mutates display configs to search for supportable/optimized configurations before core/DPM mapping runs at a chosen latency state.
- Risks/study notes: many decisions are encoded as masks and mutable scratch arrays; tracing `stage3`/`stage4` fields is essential. `optimize_dcc_mcache` mixes plane and stream indexing in the single-stream ODM path (`stream_descriptors[i]` inside a plane loop), which deserves scrutiny. The bubble-sort comment mentions `list_b` although only `list_a` exists, so comments are not fully trustworthy.
