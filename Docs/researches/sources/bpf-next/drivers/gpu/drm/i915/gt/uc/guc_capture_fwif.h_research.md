# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/guc_capture_fwif.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/guc_capture_fwif.h`
- Purpose/integration: Firmware-interface structs for GuC error capture registration, caching, and parsed output handling.
- Key symbols/deps/risks: Notable types are `__guc_capture_bufstate`, `__guc_capture_parsed_output`, `guc_debug_capture_list`, `guc_state_capture_t`, `guc_state_capture_group_t`, and `intel_guc_state_capture`. The design mixes packed firmware structs with driver-only cache/list bookkeeping; preallocation limits (`PREALLOC_NODES_MAX_COUNT`) and per-node MMIO sizing are explicit pressure points.
