# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.h`
- Purpose/integration: Exported ADS lifecycle and inspection helpers.
- Key symbols/deps/risks: Declares create/destroy/reset/init_late, policy printing, and engine-usage map/offset accessors. Small surface, but it marks ADS as a reusable subsystem rather than an implementation detail buried in GuC init.
