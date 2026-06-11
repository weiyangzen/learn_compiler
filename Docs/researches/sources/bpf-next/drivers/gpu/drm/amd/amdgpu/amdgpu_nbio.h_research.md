# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.h`
Declares NBIO register descriptions, RAS wrapper hooks, the large `amdgpu_nbio_funcs` table, and the top-level `amdgpu_nbio` state. The function table spans doorbells, PCI config windows, HDP flush offsets, ASPM, clock gating, partition queries, replay count, and register remapping.

This header is a major ASIC abstraction point for northbridge/IO access. Important symbols include `nbio_hdp_flush_reg` and the two RAS IRQ sources stored in `struct amdgpu_nbio`. Study note: many higher-level helpers only check for function-pointer presence, so backend completeness directly controls feature availability rather than compile-time configuration.
