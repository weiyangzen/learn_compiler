# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-v3s.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-v3s.h`
Purpose: local clock ID numbering for the V3s CCU driver, layered on top of DT binding headers. Important symbols/config: sparse defines such as `CLK_PLL_CPU`, `CLK_DRAM`, `CLK_MBUS`, `CLK_PLL_DDR1`; comments document intentionally reserved or externally exported slots. Dependencies/integration: these IDs index the `clk_hw_onecell_data` arrays in `ccu-sun8i-v3s.c` and must stay aligned with DT binding consumers. Risks/study notes: numbering is intentionally gapped, so array sizes and exported indices are easy to misread during extension.
