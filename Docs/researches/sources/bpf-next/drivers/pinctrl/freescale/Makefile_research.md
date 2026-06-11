# Research: sources/bpf-next/drivers/pinctrl/freescale/Makefile

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/Makefile`
Maps `CONFIG_PINCTRL_*` symbols to object files, including shared cores (`pinctrl-imx.o`, `pinctrl-imx1-core.o`, `pinctrl-mxs.o`) and per-SoC frontends like `pinctrl-imx25.o` or `pinctrl-imx28.o`. It is straightforward build glue, but it reveals architecture layering: many tiny SoC files contribute only pad tables and probe glue while common behavior lives in the shared core objects.
