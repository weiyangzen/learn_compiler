# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx1.h

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx1.h`
Declares the i.MX1/21/27 core’s domain-specific structures: `imx1_pin`, `imx1_pin_group`, `imx1_pmx_func`, and `imx1_pinctrl_soc_info`, plus the `imx1_pinctrl_core_probe()` entry point. It is the schema consumed by `pinctrl-imx1-core.c`; study it alongside the core to understand how DT parsing materializes into groups/functions without the generic radix-tree helper layer used by newer i.MX code.
