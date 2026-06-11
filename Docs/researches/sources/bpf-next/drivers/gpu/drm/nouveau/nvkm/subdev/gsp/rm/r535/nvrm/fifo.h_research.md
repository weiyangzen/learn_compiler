# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fifo.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fifo.h`
- Purpose: FIFO/channel/falcon/RC ABI header.
- Important symbols: device-info table structs, `ENGINE_INFO_TYPE`, CE fault size control, constructed falcon info, `NV_CHANNEL_ALLOC_PARAMS`, channel flag/internal-flag macros, bind/schedule controls, promote-ctx control, `rpc_rc_triggered_v17_02`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: central to `r570/fifo.c`, GR context promotion, and RC-triggered event handling; also imported by `gr.h`.
- Risks: very large surface area with many protocol-visible flags and fixed array sizes; comments warn enum ordering is guest/host compatibility-sensitive.
- Study notes: `NV_CHANNEL_ALLOC_PARAMS` is the most important structure for channel bring-up; `ENGINE_INFO_TYPE` explains how RM encodes engine tables.
