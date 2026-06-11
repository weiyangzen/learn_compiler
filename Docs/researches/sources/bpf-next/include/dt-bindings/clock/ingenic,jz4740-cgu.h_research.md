# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,jz4740-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4740-cgu.h`
JZ4740 uses the same CGU-enum pattern but documents its ordering policy directly: external clocks, PLLs, muxes/dividers, then gates in register-bit order. That comment is part of the study value because it tells you the numeric layout intentionally mirrors hardware documentation.
