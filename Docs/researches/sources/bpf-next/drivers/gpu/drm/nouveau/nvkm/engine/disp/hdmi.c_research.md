# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/hdmi.c`
Purpose: packs raw HDMI infoframe bytes into the register-oriented `packed_hdmi_infoframe` layout. Important symbols: `pack_hdmi_infoframe()`. Dependencies/integration: called by multiple generation-specific HDMI SOR writers before blasting header/subpack registers. Risks/study notes: brute-force fallthrough packing truncates beyond 17 bytes by design; correctness here directly affects all HDMI infoframe emission.
