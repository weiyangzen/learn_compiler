# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.h`
- Purpose: public declaration of the Tonga IH IP block descriptor.
- Important symbols/configuration: `tonga_ih_ip_block`.
- Dependencies: used by device IP-block registration code.
- Integration role: lets the rest of the driver attach the VI interrupt handler block during ASIC setup.
- Risks: none beyond ordinary linkage; behavior is entirely in `tonga_ih.c`.
- Study notes: purely a registration header.
