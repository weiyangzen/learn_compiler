# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qm.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qm.c`
- Purpose: SCU-backed i.MX8QM pinctrl description, with pin IDs imported from DT binding headers.
- Important symbols/configuration: `imx8qm_pinctrl_info` sets `IMX_USE_SCU` and SCU-specific pinconf/parse callbacks; there is no local enum because all pad constants come from `pads-imx8qm.h`.
- Dependencies/integration: Requires SCU IPC (`imx_pinctrl_sc_ipc_init()`), firmware SCI headers, and the generic SCU-aware core helpers. OF match is `"fsl,imx8qm-iomuxc"`.
- Risks/study notes: Very large static pad list covers many subsystems and voltage-companion control pads. Because SCU owns configuration, debugging pin state likely crosses subsystem boundaries beyond this driver.
