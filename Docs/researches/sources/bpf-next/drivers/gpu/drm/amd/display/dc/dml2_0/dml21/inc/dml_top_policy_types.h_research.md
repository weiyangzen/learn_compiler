# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_policy_types.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_policy_types.h`
- Purpose: a minimal policy header carrying non-hardware tuning inputs rather than mode description or SoC characterization.
- Important symbols: `struct dml2_policy_parameters` with `odm_combine_dispclk_threshold_khz` and `max_immediate_flip_latency`.
- Dependencies/integration: pulled into `dml_top_types.h` so policy values travel with instance initialization/options and higher-level programming flows.
- Risks: only two fields are exposed here, so policy surface is intentionally narrow; the meaning of `max_immediate_flip_latency` is not unit-documented in this header and must be verified at use sites.
- Study notes: this file is effectively a contract boundary for policy tuning, not a behavioral implementation.
