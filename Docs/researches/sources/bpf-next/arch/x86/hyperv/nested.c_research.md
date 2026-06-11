# Research: sources/bpf-next/arch/x86/hyperv/nested.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/nested.c`
- Purpose: Hyper-V nested virtualization helpers for flushing guest physical mappings.
- Important symbols/config: `hyperv_flush_guest_mapping()`, `hyperv_fill_flush_guest_mapping_list()`, `hyperv_flush_guest_mapping_range()`.
- Dependencies/integration: uses Hyper-V flush guest-physical-address hypercalls and per-CPU input buffers; exports symbols for nested virtualization consumers.
- Risks/study notes: range flush helper returns `-ENOSPC` if the list exceeds `HV_MAX_FLUSH_REP_COUNT`, signaling callers to fall back to broader flushes.
