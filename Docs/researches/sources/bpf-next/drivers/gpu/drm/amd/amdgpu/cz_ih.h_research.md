# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.h`
- Purpose: tiny public declaration header for the CZ IH IP block.
- Important symbols/config: exports `extern const struct amdgpu_ip_block_version cz_ih_ip_block;` and wraps it with `#ifndef __CZ_IH_H__`.
- Dependencies: depends on consumers already seeing `struct amdgpu_ip_block_version`; this header itself includes nothing.
- Integration role: lets other AMDGPU source files reference the Carrizo IH block descriptor defined in `cz_ih.c`.
- Risks: minimal; the only real constraint is include ordering, since the struct type must be known before this declaration is used.
- Study notes: this is the narrowest possible platform hook header, keeping the implementation boundary in `cz_ih.c`.
