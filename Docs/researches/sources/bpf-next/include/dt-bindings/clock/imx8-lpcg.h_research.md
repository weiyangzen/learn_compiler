# Research: sources/bpf-next/include/dt-bindings/clock/imx8-lpcg.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8-lpcg.h`
Tiny helper header defining LPCG bit offsets (`0,4,8,...,28`) rather than clock-tree IDs. Drivers likely use these as field positions inside LPCG register programming; risk is treating them as consumer-facing enumerations when they are really low-level layout constants.
