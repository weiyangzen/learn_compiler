# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx35.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx35.c`
Another thin newer-i.MX frontend, but with a very large pad namespace including many reserved IDs, DDR-related pads, and JTAG pins; it exports `imx35_pinctrl_pads[]`, wraps them in `imx35_pinctrl_info`, and registers `"fsl,imx35-iomuxc"` via `imx_pinctrl_probe()`. The big study note is that this file is essentially a pin-number ABI table: even “reserve” entries matter because the common core indexes pins by numeric position and DT bindings encode those positions implicitly.
