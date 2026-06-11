# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wdma.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wdma.h`
- Purpose: WDMA register offsets and masks.
- Important symbols: enable/reset/config, size/clip, destination pitch/address/offset, and debug flow control.
- Dependencies: WDMA component ops.
- Integration role: DMA egress block for writeback pipelines.
- Risks: visible code only programs this on MT8183-style layouts.
- Study notes: alpha and UV pitch are first-class registers, matching planar output handling.
