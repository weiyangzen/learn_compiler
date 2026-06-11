# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_policy.c`
- Purpose: builds synthetic SOC clock-state tables for DML and initializes default mode-evaluation policy settings.
- Important symbols: `dml2_policy_build_synthetic_soc_states`, `build_unoptimized_policy_settings`, plus internal helpers for deriving optimal clock tuples, sorting by effective bandwidth, and deduplicating/removing states.
- Dependencies: relies on `soc_bounding_box_st`, `soc_states_st`, `soc_state_bounding_box_st`, and DML policy enums from `display_mode_core_structs.h`.
- Integration role: converts coarse PMFW/bounding-box data into a DML-friendly state ladder and sets the default policy used before mode support/programming calls.
- Risks: multiple hardcoded assumptions exist, including `__DML_MAX_STATE_ARRAY_SIZE__` scanning instead of `num_states`, no active bounds check when inserting into the output table, and project-specific policy overrides that materially change validation behavior.
- Study notes: the synthetic-state builder sorts by limiting bandwidth, not by raw clock values; that matters when reading later “lowest supported state” decisions.
