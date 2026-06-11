# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_ih.h

Source group: `group-001366-0c97df607f7a`
Grouped report: `Docs/researches/groups/group-001366-0c97df607f7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_ih.h`
Purpose: minimal public header for the Vega20 IH block.

Important symbols/configuration: it exports `vega20_ih_ip_funcs` and `vega20_ih_ip_block`, which are the only externally visible integration points from `vega20_ih.c`.

Dependencies/integration role: it assumes prior visibility of `struct amd_ip_funcs` and `struct amdgpu_ip_block_version` from core amdgpu headers. Other compilation units include this header to register or reference the Vega20 IH implementation.

Risks/study notes: very low logic risk here, but it exposes only block-level symbols, not helper APIs; consumers must include the right core type definitions first.
