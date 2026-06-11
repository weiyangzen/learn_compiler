# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6q.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6q.c`
- Purpose: i.MX6Q variant of the generic pinctrl driver, describing pad IDs and registering the platform driver.
- Important symbols/configuration: `enum imx6q_pads` and `imx6q_pinctrl_pads[]` define the pin namespace; `imx6q_pinctrl_info` sets `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`.
- Dependencies/integration: Matches `"fsl,imx6q-iomuxc"` and uses `imx_pinctrl_probe()` unchanged. The driver name is `"imx6q-pinctrl"`.
- Risks/study notes: This file and `imx6dl.c` are structurally very similar; review differences in pad inventory and GPR string carefully during backports or refactors.
