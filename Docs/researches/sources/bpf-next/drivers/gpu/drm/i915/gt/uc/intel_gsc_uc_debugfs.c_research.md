# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.c`
- Purpose/integration: Registers a single GT debugfs file, `gsc_info`, that dumps GSC firmware/load state through `intel_gsc_uc_load_status()`.
- Key symbols/deps/risks: `gsc_info_show()` gates on `intel_gsc_uc_is_supported()` and uses the GT debugfs helper macro `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE`. Thin wrapper only; no state mutation.
