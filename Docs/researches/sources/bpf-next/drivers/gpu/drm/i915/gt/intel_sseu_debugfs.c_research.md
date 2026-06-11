# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu_debugfs.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu_debugfs.c`
- Purpose: debugfs reporting for available versus currently enabled SSEU topology.
- Important symbols: `intel_sseu_status()`, `intel_sseu_debugfs_register()`, plus generation-specific device-status readers `cherryview_sseu_device_status()`, `bdw_sseu_device_status()`, `gen9_sseu_device_status()`, `gen11_sseu_device_status()`.
- Behavior: prints static device info from `gt->info.sseu`, then under runtime PM reads power-gating ACK/status registers to synthesize the currently enabled slice/subslice/EU counts.
- Dependencies: debugfs registration helpers, runtime PM, uncore MMIO, `intel_sseu_set_info()`, and GT info discovered by `intel_sseu.c`.
- Integration role: observability layer for checking how runtime power gating affects actual engine topology versus fused capability.
- Risks: runtime status reconstruction is approximate and generation-limited; Gen10+ comment notes uncertainty around valid SS masks. Only Gen8+ is supported.
- Study notes: useful companion to `intel_sseu.c` because it shows which fields are treated as static capability versus dynamic power state.
