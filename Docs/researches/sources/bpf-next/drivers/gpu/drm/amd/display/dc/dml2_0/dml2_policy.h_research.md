# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.h`
- Purpose: declares the synthetic-SOC-state builder API and the default-policy initializer.
- Important symbols: parameter/scratch structs for `dml2_policy_build_synthetic_soc_states` and `build_unoptimized_policy_settings`.
- Dependencies: only includes `display_mode_core_structs.h`, so it is narrowly scoped to DML data-model types.
- Integration role: provides the wrapper/translation code with the contract for generating and consuming DML SOC state tables.
- Risks: scratch/output management is manual; callers must supply persistent storage and valid state arrays.
- Study notes: the split between `params` and `scratch` makes reuse cheap and avoids stack-heavy recomputation in callers.
