# Research: sources/bpf-next/include/dt-bindings/clock/imx93-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx93-clock.h`
i.MX93 clock IDs cover PLL/PFD outputs, A55/M33/bus clocks, a large peripheral set, many explicit gate clocks, and a few IMX91-specific aliases near the tail. The mixed `IMX93_*` and `IMX91_*` names are the standout risk: ABI reuse across close derivatives is visible in the header, so consumers must not overfit names to one exact SoC string.
