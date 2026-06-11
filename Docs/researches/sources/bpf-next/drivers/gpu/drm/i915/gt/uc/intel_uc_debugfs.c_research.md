# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.c

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.c`
- Purpose: top-level debugfs registration for the `uc` subtree and an aggregate usage view.
- Important symbols: `uc_usage_show()` prints supported/wanted/used triplets for GuC, HuC, and GuC submission; `intel_uc_debugfs_register()` creates `uc/`, stores the root in `uc->guc.dbgfs_node`, and delegates sub-registration to GSC, GuC, and HuC debugfs helpers.
- Dependencies: debugfs helpers plus each subsystem’s debugfs registration function.
- Integration role: user-facing diagnostics entrypoint for the whole uC stack.
- Risks/study note: small file, but `supported/wanted/used` output is a quick way to validate higher-level enablement logic from `intel_uc.c`.
