# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ads.c`
- Purpose/integration: Builds, lays out, initializes, resets, and tears down the GuC ADS blob, including policies, GT system info, engine-usage records, MMIO save/restore regsets, golden contexts, workaround KLVs, capture lists, and private data.
- Key symbols/deps/risks: Offset/size calculators (`guc_ads_*_offset/size()`), regset builders (`guc_mmio_reg_state_create/init()`), golden-context setup (`guc_prep_golden_context()`, `guc_init_golden_context()`), capture-list population, and WA-KLV generation are the core mechanisms. This is dense binary-layout code: page alignment, GGTT offsets, engine-class mapping, MCR steering, and duplicated init-vs-init_late phases are the major study areas and failure points.
