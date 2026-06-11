# Research: sources/bpf-next/drivers/soc/mediatek/mt8195-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8195-mmsys.h`
Purpose: MT8195 VDO0/VDO1/VPPSYS-related routing and control register definitions.

Important symbols/config:
- Very large set of mux input/output masks for VDO0 paths among OVL, DSC, DITHER, MERGE, DSI, DP, WDMA, virtual outputs.
- VDO1 register block constants for merge-to-mixer chaining and output selection.
- VPPSYS1 control registers/constants for DCM and resize/merge switching.
- Two route tables: `mmsys_mt8195_routing_table[]` for VDO0 and `mmsys_mt8195_vdo1_routing_table[]` for VDO1.

Dependencies/integration:
- Consumed by `mtk-mmsys.c` for MT8195 VDO/VPP domain support.
- Non-routing symbols are also used by helper APIs like `mtk_mmsys_merge_async_config()`, `...mixer_in_config()`, and VPP resize/DCM helpers.

Risks/study notes:
- Many logical destinations are multiplexed through “virtual” outputs; route interpretation requires tracking whether a path is encoded as SEL_IN or SOUT.
- Contains comments like `/* NEED CONFIRM */` elsewhere in the driver for MT8195 PMIC wrapper, but not here; this header appears intended as authoritative SoC topology data.
