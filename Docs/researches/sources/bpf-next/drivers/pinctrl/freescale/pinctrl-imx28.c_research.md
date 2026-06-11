# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx28.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx28.c`
Defines i.MX28’s MXS-family pad inventory and register block layout, then hands control to `mxs_pinctrl_probe()` using `mxs_pinctrl_soc_data` with `.muxsel = 0x100`, `.drive = 0x300`, and `.pull = 0x600`. Like `imx23`, it is static SoC metadata plus match/probe glue; risks are restricted to wrong enum ordering or register offsets, which would corrupt the common MXS driver’s interpretation.
