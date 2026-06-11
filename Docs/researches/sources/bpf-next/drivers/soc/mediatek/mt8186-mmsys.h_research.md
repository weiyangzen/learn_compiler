# Research: sources/bpf-next/drivers/soc/mediatek/mt8186-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8186-mmsys.h`
Purpose: MT8186 MMSYS routing and DPI output-format programming constants.

Important symbols/config:
- DPI format control at `MT8186_MMSYS_DPI_OUTPUT_FORMAT` with four enumerated formats.
- OVL, RDMA, DSI, DPI routing registers and masks around `0xF04..0xF44`.
- `mmsys_mt8186_routing_table[]` includes extra “go blend” programming via `MT8186_MMSYS_OVL_CON`, not just mux selection.
- `MT8186_MMSYS_SW0_RST_B` provides the reset base.

Dependencies/integration:
- Used by `mtk-mmsys.c` for both route programming and `mtk_mmsys_ddp_dpi_fmt_config()`.
- The route table assumes DDP component IDs like `OVL_2L0`, `RDMA1`, `DPI0`.

Risks/study notes:
- Some logical edges require three writes: MOUT, SEL_IN, and OVL control bits.
- Format values are shared with public `MTK_DPI_*` enums via `mtk-mmsys.c`; mismatch would break output format switching.
