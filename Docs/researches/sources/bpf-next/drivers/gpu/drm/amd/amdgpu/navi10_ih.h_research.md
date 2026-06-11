# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.h

Source group: `group-001353-7a7edc66ed29`
Grouped report: `Docs/researches/groups/group-001353-7a7edc66ed29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/navi10_ih.h`
- Purpose: public declaration header for the Navi10 IH IP block.
- Important symbols: `extern const struct amdgpu_ip_block_version navi10_ih_ip_block;`.
- Dependencies: consumed by code that assembles AMDGPU IP blocks; assumes AMDGPU core type definitions are already in scope.
- Integration role: this is the entry point that lets the wider driver register/select the Navi10 IH implementation.
- Risks: minimal in isolation; the header exposes only the block symbol, so all behavioral details live in the C file.
- Study notes: useful as a boundary marker when tracing how ASIC-specific IH implementations are wired into the AMDGPU IP-block table.
