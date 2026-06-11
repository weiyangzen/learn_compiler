# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mn.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mn.c`
- Purpose: i.MX8M Nano-specific pinctrl descriptor file.
- Important symbols/configuration: Adds boot-mode pads near the start of the enum; `imx8mn_pinctrl_info` uses `.gpr_compatible = "fsl,imx8mn-iomuxc-gpr"`.
- Dependencies/integration: Standard OF/platform hookup through `"fsl,imx8mn-iomuxc"` and `imx_pinctrl_probe()`.
- Risks/study notes: Extremely similar to `imx8mm.c`; likely easy to introduce copy/paste mistakes during updates. When comparing SoC support, the meaningful content is the pad list, not the control flow.
