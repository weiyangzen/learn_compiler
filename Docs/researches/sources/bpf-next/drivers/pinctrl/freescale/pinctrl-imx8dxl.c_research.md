# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8dxl.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8dxl.c`
- Purpose: SCU-managed pinctrl driver for i.MX8DXL, using pin definitions from DT binding headers rather than a local enum.
- Important symbols/configuration: `imx8dxl_pinctrl_info` sets `.flags = IMX_USE_SCU` and routes pinconf/parse operations to `imx_pinconf_get_scu`, `imx_pinconf_set_scu`, and `imx_pinctrl_parse_pin_scu`; probe performs `imx_pinctrl_sc_ipc_init()` before generic probe.
- Dependencies/integration: Depends on `<dt-bindings/pinctrl/pads-imx8dxl.h>` and `<linux/firmware/imx/sci.h>`. OF match is `"fsl,imx8dxl-iomuxc"`, and `MODULE_DEVICE_TABLE` is exported.
- Risks/study notes: This marks a design shift from MMIO-centric pad control to SCU IPC mediation. Failures can occur before probe reaches the generic core if SCU IPC setup fails.
