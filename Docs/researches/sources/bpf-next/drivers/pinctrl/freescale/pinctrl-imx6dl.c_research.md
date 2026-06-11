# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6dl.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6dl.c`
- Purpose: SoC description for i.MX6 DualLite pin control, with no custom runtime behavior.
- Important symbols/configuration: `imx6dl_pinctrl_info` exposes the pad table and `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`, notably reusing the i.MX6Q GPR compatible string.
- Dependencies/integration: DT compatible is `"fsl,imx6dl-iomuxc"`; `platform_driver` registers `imx6dl_pinctrl_probe()` which delegates to the common core.
- Risks/study notes: The shared GPR compatible string is easy to miss and matters when comparing 6DL vs 6Q behavior. Like other descriptor-only files, any numbering mistake silently misroutes pads.
