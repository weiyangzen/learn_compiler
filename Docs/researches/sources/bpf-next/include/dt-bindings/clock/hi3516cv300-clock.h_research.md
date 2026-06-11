# Research: sources/bpf-next/include/dt-bindings/clock/hi3516cv300-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi3516cv300-clock.h`
HiSilicon Hi3516CV300 binding with two visible namespaces: core CRG clocks `0..21` and a separate sysctrl CRG `HI3516CV300_WDT_CLK` at `1`. Consumers depend on using the right provider node because numbers repeat across domains; study note: the file is short, but the repeated low IDs make controller context part of the ABI.
