# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8183.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8183.h`
- Purpose: packed shared-memory schema for MT8183-side ISP/MDP subframe config emitted toward SCP/VPU.
- Important symbols: `IMG_MAX_SUBFRAMES_8183`, per-component structs like `mdp_rdma_data_8183`, `mdp_rsz_data_8183`, `mdp_wrot_data_8183`, `mdp_wdma_data_8183`, and top-level `img_config_8183`.
- Dependencies: `mtk-mdp3-type.h` and `__packed` ABI assumptions.
- Integration role: platform-specific config payload layout used by higher-level generic `img_config` union.
- Risks: hard ABI lock with SCP firmware, hinted by the MD5 comment; all field widths are fixed and compact.
- Study notes: 8183 uses many `u16`/bitfield-packed frame fields, unlike the wider 8195 layout.
