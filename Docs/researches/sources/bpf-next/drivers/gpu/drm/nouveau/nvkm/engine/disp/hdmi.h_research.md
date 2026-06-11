# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.h`
Purpose: small header for the packed HDMI infoframe representation and packer declaration. Important symbols: `struct packed_hdmi_infoframe`, `pack_hdmi_infoframe()`. Dependencies/integration: shared across generation backends implementing HDMI infoframe writes. Risks/study notes: the struct encodes the implicit register ABI expected by all those backends.
