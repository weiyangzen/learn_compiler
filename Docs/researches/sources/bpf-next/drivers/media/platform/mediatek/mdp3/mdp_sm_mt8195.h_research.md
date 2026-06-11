# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8195.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8195.h`
- Purpose: packed shared-memory schema for MT8195/MT8188-class pipelines.
- Important symbols: `IMG_MAX_SUBFRAMES_8195`, richer per-block structs for RDMA/FG/HDR/AAL/RSZ/TDSHP/COLOR/OVL/PAD/TCC/WROT/WDMA, and `img_config_8195`.
- Dependencies: `mtk-mdp3-type.h`.
- Integration role: newer, wider ABI used by `img_config`/`img_compparam` unions and SoC config logic.
- Risks: ABI drift would be severe; struct breadth makes partial initialization bugs likely if generator code misses fields.
- Study notes: 8195 schema expands many 8183 `u16` fields to `u32` and adds more tuning/performance knobs.
