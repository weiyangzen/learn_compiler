# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mm.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mm.c`
- Purpose: Mainline-style i.MX8M Mini pad registration using a local enum and conventional `soc_info`.
- Important symbols/configuration: `imx8mm_pinctrl_info` sets `.gpr_compatible = "fsl,imx8mm-iomuxc-gpr"`; OF match stores `.data = &imx8mm_pinctrl_info`, though probe passes the global directly.
- Dependencies/integration: Matched by `"fsl,imx8mm-iomuxc"`; includes `module.h` and exports standard module metadata.
- Risks/study notes: This is structurally close to `imx8mn.c`/`imx8mp.c`; differences are mostly pad inventory and compatible strings. The redundant `.data` in match table is a recurring minor pattern.
