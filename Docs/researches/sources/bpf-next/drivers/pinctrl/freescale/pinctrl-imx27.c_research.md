# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx27.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx27.c`
Thin i.MX27 wrapper over the older `imx1`-style core: it defines port-based pad IDs and a static pin descriptor table, exposes them via `imx27_pinctrl_info`, and binds `"fsl,imx27-iomuxc"` to `imx1_pinctrl_core_probe()`. The notable integration detail is architectural reuse: despite being i.MX27, it shares the legacy register/mux model with i.MX1 rather than the newer `pinctrl-imx.c` core.
