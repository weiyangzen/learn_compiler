# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_hwconfig.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_hwconfig.c`
- Purpose: fetches the GuC HWConfig KLV blob, first discovering size via a zeroed query and then retrieving the payload into driver-owned memory.
- Important symbols: `__guc_action_get_hwconfig()`, `guc_hwconfig_discover_size()`, `guc_hwconfig_fill_buffer()`, platform gate `has_table()`, and public init/fini entry points on `intel_gt`.
- Dependencies/integration: uses MMIO GuC action transport, transient GGTT/VMA mapping for the transfer, and stores the opaque blob under `gt->info.hwconfig` for later consumers.
- Risks/study notes: support is explicitly gated to Alder Lake-P and IP `>= 12.55`; this file does not parse the blob, only transports it; `-ENXIO` is normalized to `-ENOENT` for “table unavailable”.
