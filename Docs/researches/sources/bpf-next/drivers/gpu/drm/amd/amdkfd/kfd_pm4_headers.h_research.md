# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers.h

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers.h`
- Purpose: shared/legacy PM4 header definitions and older MAP_PROCESS layouts.
- Important symbols/configuration: `union PM4_MES_TYPE_3_HEADER`, `struct pm4_map_process`, `struct pm4_map_process_scratch_kv`, and `CACHE_FLUSH_AND_INV_TS_EVENT`.
- Dependencies: standard integer types only; consumed by PM4-encoding code that needs exact packet struct layout.
- Integration role: provides ABI-level C struct overlays for packet words, especially older map-process forms.
- Risks: bitfield packing and naming are hardware-ABI-sensitive; this file defines only a subset of PM4 packets, so callers must pair it with ASIC-specific headers.
- Study notes: compare the older `page_table_base:28`/`bitfields10` layout here with the later AI/VI packet headers to see how MAP_PROCESS evolved.
