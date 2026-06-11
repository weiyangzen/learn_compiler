# Research: sources/bpf-next/include/dt-bindings/clock/imx8-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8-clock.h`
This header is not a SoC-global tree but a set of LPCG and ACM local clock IDs for i.MX8 subsystems (`LSIO`, `Connectivity`, `ADMA`, `ACM`). Integration role is to index per-block gate/control bits in DT, so risks are domain confusion and assuming these values are comparable across controller types.
