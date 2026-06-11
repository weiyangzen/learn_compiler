# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/Makefile

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/Makefile`
- Purpose: large Kbuild manifest for NXP i.MX-family DTBs and some overlay bundles.
- Important configuration: many `dtb-$(CONFIG_SOC_IMX...) += ...` blocks partition outputs by SoC family from i.MX1 through i.MXRT; `*-dtbs := base.dtb overlay.dtbo` variables define composite build targets for overlay-enabled combinations.
- Dependencies: depends on the corresponding DTS/DTBO sources and kernel overlay build support.
- Integration role: central build registry for the `arch/arm/boot/dts/nxp/imx` subtree, including both plain DTBs and paired base-plus-overlay outputs.
- Risks: this file is long enough that duplication and skew are realistic. The overlay section shows subtle coupling, e.g. `imx53-qsrb-hdmi-dtbs` reuses `imx53-qsb-hdmi.dtbo`, so rename/move mistakes could silently break packaging. Massive board lists also make backport conflicts likely.
- Study notes: separate pure DTB lines from `*-dtbs` bundle variables; the latter are the parts that express overlay relationships rather than standalone board artifacts.
