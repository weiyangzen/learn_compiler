# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.h`
- Purpose: shared MDP3 pixel-format, frame, crop, limit, and stream-type definitions plus inline color-code helpers.
- Important symbols: `MDP_COLOR(...)` bitfield encoding and accessor macros define the internal pixel-format ABI; `enum mdp_ycbcr_profile`, `struct mdp_format`, `mdp_limit`, `mdp_frame`, and `mdp_frameparam` shape all format/crop/stream state.
- Dependencies/integration: includes `mtk-img-ipi.h` and VB2/V4L2 types; exported helpers declared here are implemented in `regs.c` and used by M2M and likely command/VPU code.
- Risks/study notes: color enum values are effectively firmware/hardware contract data, not cosmetic constants; `mdp_frame` carries feature flags (`hdr`, `dre`, `sharpness`, `dither`) but this subset does not show where they are consumed.
