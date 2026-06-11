# Research: sources/bpf-next/include/dt-bindings/clock/imx8ulp-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8ulp-clock.h`
i.MX8ULP collects multiple controller-local enums (`CGC1`, `CGC2`, `PCC3`, `PCC4`, `PCC5`, `LPAV SIM`) in one include file. The important integration detail is repeated numbering across blocks and a mix of clock-tree, gate, and DMA-channel-associated clocks, so every ID only makes sense together with its provider.
