# Research: sources/bpf-next/include/dt-bindings/clock/imx27-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx27-clock.h`
i.MX27 extends the earlier i.MX style with more buses, muxes, and gate variants, including separate IPG, AHB, and baud gates for the same peripherals. ABI risk comes from the dense flat namespace and similar names (`SSI*_IPG_GATE` vs `SSI*_BAUD_GATE`), so subsystem grouping is the easiest way to study it.
