# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.h`
- Purpose: header exposing the CIK IH IP block descriptor.
- Important symbols/configuration: `extern const struct amdgpu_ip_block_version cik_ih_ip_block;`.
- Dependencies: consumed by common ASIC assembly code in `cik.c`.
- Integration role: lets `cik_set_ip_blocks` register the IH block.
- Risks: none in the header itself.
- Study notes: pair with `cik_ih.c` to see how AMDGPU’s IP block framework externalizes subsystems.
