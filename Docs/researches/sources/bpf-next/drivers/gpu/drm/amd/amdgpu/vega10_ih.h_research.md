# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.h

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.h`
- Purpose: public declarations for Vega10 IH IP objects.
- Important symbols/config:
  - `extern const struct amd_ip_funcs vega10_ih_ip_funcs`.
  - `extern const struct amdgpu_ip_block_version vega10_ih_ip_block`.
- Dependencies:
  - Imported by code that instantiates or references the Vega10 IH block.
- Integration role:
  - Simple interface header for the IH implementation.
- Risks:
  - No private constants or helpers here; this is purely linkage-facing.
- Study notes:
  - Useful only as the symbol declaration companion to `vega10_ih.c`.
