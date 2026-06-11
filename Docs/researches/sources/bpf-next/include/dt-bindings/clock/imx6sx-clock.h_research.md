# Research: sources/bpf-next/include/dt-bindings/clock/imx6sx-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx6sx-clock.h`
i.MX6SX is a very broad CCM enum covering PLLs, muxes, podfs, display/media/network roots, CAN/ECSPI/UART selections, and numerous CCGR gates. It is consumed as a stable numeric ABI by DTS and the clock driver; risk is mostly maintenance complexity because similarly named root/podf/output entries are easy to confuse.
