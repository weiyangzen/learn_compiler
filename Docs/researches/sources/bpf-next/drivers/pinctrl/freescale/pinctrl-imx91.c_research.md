# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx91.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx91.c`
- Purpose: Newer i.MX91 pinctrl front-end with a compact pad set and zero-offset quirk.
- Important symbols/configuration: `imx91_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID` and does not declare a GPR compatible string. Pad coverage includes DAP, GPIO, ENET1/2, SD1/2/3, I2C, UART, PDM, SAI1, and watchdog.
- Dependencies/integration: Standard probe wrapper with OF match `"fsl,imx91-iomuxc"` and module metadata.
- Risks/study notes: Compared with older files, the code is cleaner and shorter, but the absence of `gpr_compatible` is a meaningful configuration difference. `ZERO_OFFSET_VALID` suggests the common core must treat offset `0` as a real register.
