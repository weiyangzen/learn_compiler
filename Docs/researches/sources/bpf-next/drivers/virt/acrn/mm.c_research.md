# Research: sources/bpf-next/drivers/virt/acrn/mm.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/acrn/mm.c`
- Purpose: manages guest memory mappings for ACRN VMs, including MMIO mappings and RAM mappings from userspace memory into guest physical space.
- Important symbols: `acrn_mm_region_add/del()`, `acrn_vm_memseg_map/unmap()`, `acrn_vm_ram_map()`, `acrn_vm_all_ram_unmap()`, helper `modify_region()`.
- Dependencies/integration: uses `hcall_set_memory_regions()`, pinned user pages, `vmap()`, `follow_pfnmap_*()` for PFNMAP VMAs, and per-VM `regions_mapping` bookkeeping for cleanup.
- Risks: RAM mapping path is complex and failure-sensitive; it mixes long-term pinning, compound-page handling, and a fixed `ACRN_MEM_MAPPING_MAX` slot table; `regions_mapping_count` is decremented on some failures but not compacted, so consumers must treat entries carefully; page pinning always requests `FOLL_WRITE`.
- Study notes: there are two distinct RAM cases: direct PFNMAP passthrough and pinned/vmapped anonymous/file-backed memory converted into batched hypervisor region ops.
