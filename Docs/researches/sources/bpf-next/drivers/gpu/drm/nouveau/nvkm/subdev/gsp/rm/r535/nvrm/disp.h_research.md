# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/disp.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/disp.h`
- Purpose: large display-control ABI header for GSP/RM.
- Important symbols: internal display write/static-info controls, DP caps/config structs, connector/or/head queries, backlight/HDMI/EDID/AUX/channel pushbuffer structs, many bitfield macros.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed heavily by `r570/disp.c`; also supports r535 ACPI/system-info and display channel plumbing.
- Risks: duplicate macro names appear in the excerpt; bitfield macros are protocol-defining and fragile; many fixed-size buffers and packed control payloads.
- Study notes: split mentally into object classes: internal display controls, DP link controls, DFP/connector queries, and display DMA/PIO channel allocation ABI.
