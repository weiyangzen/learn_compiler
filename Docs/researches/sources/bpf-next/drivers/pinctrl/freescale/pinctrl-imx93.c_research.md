# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx93.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx93.c`
- Purpose: i.MX93 pinctrl description, very close in shape to i.MX91 but with GPR support enabled.
- Important symbols/configuration: `imx93_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID` and `.gpr_compatible = "fsl,imx93-iomuxc-gpr"`; pad inventory largely mirrors the i.MX91 set.
- Dependencies/integration: OF compatible is `"fsl,imx93-iomuxc"`; generic probe and module metadata are used.
- Risks/study notes: This file is a strong A/B comparison against `imx91.c`: same modern minimal structure, but different GPR integration. That difference is likely more important than the small naming changes in the pad enum.
