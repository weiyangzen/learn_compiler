# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/disp.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/disp.h`
- Purpose: extracted 570-series display RM ABI: control command IDs, connector/DP/static-info structs, pushbuffer/channel allocation structs, and many bitfield constants.
- Important symbols/config: `NV2080_CTRL_INTERNAL_DISPLAY_GET_STATIC_INFO_PARAMS`, `NV0073_CTRL_*` command IDs, DP capability structs, backlight brightness structs, `NV2080_CTRL_INTERNAL_DISPLAY_CHANNEL_PUSHBUFFER_PARAMS`, `NV50VAIO_CHANNELDMA_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`; consumers will need bitfield helpers/macros elsewhere to interpret the `X:Y` comments.
- Integration role: this is the binary contract for display control RPC/control paths in r570 RM support.
- Risks: duplicate defines (`NV0073_CTRL_CMD_DP_GET_CAPS` appears twice); many capabilities are encoded as raw bitfields without helper accessors, so call sites must mask/shit correctly.
- Study notes: the file mixes high-level control params with low-level channel DMA ABI, so it is both a discovery header and a submission-channel ABI source.
