# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mp.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mp.c`
- Purpose: SoC pad database and registration code for i.MX8M Plus.
- Important symbols/configuration: Extends the 8M family pattern with HDMI-related pads (`HDMI_DDC_*`, `HDMI_CEC`, `HDMI_HPD`); `imx8mp_pinctrl_info` sets `.gpr_compatible = "fsl,imx8mp-iomuxc-gpr"`.
- Dependencies/integration: OF compatible is `"fsl,imx8mp-iomuxc"`; module metadata is provided.
- Risks/study notes: Functionally simple, but the pad inventory now spans HDMI in addition to the familiar ENET/SD/NAND/SAI/ECSPI/I2C/UART groups, so family comparisons should not assume identical capability sets.
