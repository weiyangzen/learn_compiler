# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.h`
- Purpose/integration: Data model for GSC state plus small inline capability checks.
- Key symbols/deps/risks: `struct intel_gsc_uc` embeds generic firmware state, release/security versions, stolen-memory VMA/iomap, GSCCS context, ordered workqueue actions, and proxy channel/component state. Study note: the struct makes clear that GSC “running” depends on both firmware upload and later proxy establishment; the header also declares `intel_gsc_uc_suspend()`, whose definition is not visible in the provided subset.
