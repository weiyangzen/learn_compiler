# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qxp.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qxp.c`
- Purpose: SCU-managed pinctrl registration for i.MX8QXP.
- Important symbols/configuration: Same SCU pattern as `imx8qm.c`/`imx8dxl.c`: `.flags = IMX_USE_SCU`, SCU pinconf callbacks, and SCU IPC initialization in probe. Pad constants come from `<dt-bindings/pinctrl/pads-imx8qxp.h>`.
- Dependencies/integration: Matches `"fsl,imx8qxp-iomuxc"` and depends on SCI firmware interfaces plus the common i.MX core.
- Risks/study notes: The file mixes conventional peripheral pins with SCU, CSI, MIPI, and QSPI banks in one long descriptor list. Since there is no local enum, binding header stability is part of the ABI surface.
