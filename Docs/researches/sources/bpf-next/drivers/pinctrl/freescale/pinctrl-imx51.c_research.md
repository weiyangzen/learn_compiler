# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx51.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx51.c`
- Purpose: i.MX51-specific front-end for the generic Freescale/NXP pinctrl core.
- Important symbols/configuration: Very large `enum imx51_pads` includes many `RESERVE*` entries to keep hardware numbering intact; `imx51_pinctrl_info` only supplies `.pins`/`.npins` and does not declare a GPR companion block.
- Dependencies/integration: DT match is `"fsl,imx51-iomuxc"`; `imx51_pinctrl_probe()` is a direct wrapper over `imx_pinctrl_probe()`. No custom callbacks or per-pad logic are implemented here.
- Risks/study notes: The file duplicates pad names in both enum and descriptor array; drift between them is the main maintenance hazard. The long reserved tail indicates this numbering is layout-sensitive, not a compact logical list.
