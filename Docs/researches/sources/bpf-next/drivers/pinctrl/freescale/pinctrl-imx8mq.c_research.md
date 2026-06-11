# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mq.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mq.c`
- Purpose: i.MX8MQ pinctrl driver with standard pad tables plus suspend/resume integration.
- Important symbols/configuration: `imx8mq_pinctrl_info` includes `.gpr_compatible = "fsl,imx8mq-iomuxc-gpr"`; the platform driver attaches `.pm = pm_sleep_ptr(&imx_pinctrl_pm_ops)`, which is unique among the files shown here.
- Dependencies/integration: OF match is `"fsl,imx8mq-iomuxc"`; still uses direct `imx_pinctrl_probe()` without match-data selection.
- Risks/study notes: The PM hook is the standout difference. Any study of suspend behavior in the generic i.MX pinctrl stack should include this file because it is the only visible caller wiring in `imx_pinctrl_pm_ops`.
