# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7d.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7d.c`
- Purpose: Combined driver for normal i.MX7D pads and the separate LPSR pad bank.
- Important symbols/configuration: Two pad enums/arrays and two `imx_pinctrl_soc_info` blocks are defined; `imx7d_lpsr_pinctrl_info` uses `.flags = ZERO_OFFSET_VALID`; probe selects between them via `of_device_get_match_data()`.
- Dependencies/integration: Matches `"fsl,imx7d-iomuxc"` and `"fsl,imx7d-iomuxc-lpsr"`; main info block also sets `.gpr_compatible = "fsl,imx7d-iomuxc-gpr"`.
- Risks/study notes: This file is structurally similar to `imx6ul.c` but for i.MX7D. When studying the core, compare how LPSR/SNVS-style sub-blocks are modeled through separate `soc_info` instances instead of conditional logic inside the core.
