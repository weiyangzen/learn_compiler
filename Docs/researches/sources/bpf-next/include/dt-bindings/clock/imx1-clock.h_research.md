# Research: sources/bpf-next/include/dt-bindings/clock/imx1-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx1-clock.h`
i.MX1 binding is a compact flat enumeration from `IMX1_CLK_DUMMY` through `IMX1_CLK_USBD_GATE`, capped by `IMX1_CLK_MAX`. DT consumers and the i.MX1 CCM driver use these IDs as stable indices; risk is low, but the list mixes sources, derived clocks, and gates in one namespace.
