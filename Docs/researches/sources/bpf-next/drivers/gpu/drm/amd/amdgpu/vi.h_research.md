# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.h`

- Purpose: minimal public header for VI-family helpers exposed to other AMDGPU code.
- Important symbols: `VI_FLUSH_GPU_TLB_NUM_WREG` looks like a small family-specific constant; exported functions are `vi_srbm_select`, `vi_set_virt_ops`, `vi_set_ip_blocks`, and `legacy_doorbell_index_init`.
- Dependencies: requires `struct amdgpu_device`; actual implementations live in `vi.c`.
- Integration role: provides the narrow surface other blocks need to select SRBM register instances, install virtualization ops, populate IP blocks, and initialize doorbell indices.
- Risks/study: very small header, but its exported functions are central setup hooks; most behavior is hidden in `vi.c`, so this file is mainly a map of the externally consumed entry points.
