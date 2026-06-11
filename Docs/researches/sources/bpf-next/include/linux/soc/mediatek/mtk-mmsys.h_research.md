# Research: sources/bpf-next/include/linux/soc/mediatek/mtk-mmsys.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/mtk-mmsys.h`
- Purpose: helper API for MediaTek display MMSYS routing and block configuration.
- Important symbols: `enum mtk_ddp_comp_id`, `enum mtk_dpi_out_format_con`, and helpers like `mtk_mmsys_ddp_connect()`, `*_disconnect()`, `*_dpi_fmt_config()`, merge/HDR/mixer/VPP config functions.
- Dependencies/integration: integrates display pipeline components with optional `struct cmdq_pkt *` so settings can be issued synchronously or through CMDQ.
- Risks/study notes: `enum mtk_ddp_comp_id` is shared identity/ABI across multiple display helpers and mutex code, so ordering stability matters.
