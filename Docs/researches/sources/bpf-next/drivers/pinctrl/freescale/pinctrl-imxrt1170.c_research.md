# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imxrt1170.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imxrt1170.c`
- Purpose: Same pattern as RT1050, but for i.MX RT1170; defines the visible pad namespace and registers a thin platform driver.
- Important symbols: `enum imxrt1170_pads`, `imxrt1170_pinctrl_pads[]`, `imxrt1170_pinctrl_info` with `gpr_compatible = "fsl,imxrt1170-iomuxc-gpr"`, OF match `"fsl,imxrt1170-iomuxc"`.
- Dependencies/integration: generic logic is delegated to `imx_pinctrl_probe()` from the common i.MX pinctrl core; registration happens at `arch_initcall`, so this is built-in early-init style code.
- Risks/study notes: large manual tables across EMC/AD/SD/DISP banks are the main maintenance surface; like RT1050, correctness depends on one-to-one ordering between enum constants and descriptor array.
