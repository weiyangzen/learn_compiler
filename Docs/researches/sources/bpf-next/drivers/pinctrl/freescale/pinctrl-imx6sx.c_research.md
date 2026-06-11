# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6sx.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6sx.c`
- Purpose: SoC-specific pad table for i.MX6 SoloX.
- Important symbols/configuration: `imx6sx_pinctrl_info` defines `.gpr_compatible = "fsl,imx6sx-iomuxc-gpr"`; the pad set spans GPIO, CSI, ENET, LCD, NAND, QSPI, RGMII, SD, and USB HSIC.
- Dependencies/integration: Standard `"fsl,imx6sx-iomuxc"` OF match and `imx_pinctrl_probe()` handoff.
- Risks/study notes: Naming is slightly inconsistent in the enum (`MX6Sx_PAD_RESERVE*` vs `MX6SX_PAD_*`), which is harmless in C but easy to stumble over in searches and automated transformations.
