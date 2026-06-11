# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_vi.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_vi.c`
- Purpose: VI/CIK PM4 packet builders and shared `pm_build_pm4_header`.
- Important symbols/configuration: `pm_build_pm4_header`, `pm_map_process_vi`, `pm_runlist_vi`, `pm_set_resources_vi`, `pm_map_queues_vi`, `pm_unmap_queues_vi`, `pm_query_status_vi`, `pm_release_mem_vi`, and exported `kfd_vi_pm_funcs`.
- Dependencies: VI packet layout header `kfd_pm4_headers_vi.h`, PM4 opcode constants, and generic KFD queue/process structures.
- Integration role: backend used by `pm_init` for CIK/VI-era ASICs and reused for CIK because the comment states their PM4 packet structures match VI.
- Risks: packet field widths are older and narrower than AI/v9; no dequeue-wait-count support here; `pm_release_mem_vi` emits cache flush + interrupt semantics directly, so its layout must stay firmware-exact.
- Study notes: this file is the simplest reference for packet flow because it lacks later debug/XNACK/per-engine extensions.
