# Research: sources/bpf-next/include/dt-bindings/clock/qcom,milos-videocc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,milos-videocc.h`
Purpose: Milos video clock-controller IDs. It exposes a compact set for MVS0/MVS0C, sleep/XO, resets, and two GDSCs, indicating a small dedicated video CC provider. Risk: the `*_DIV_CLK_SRC`, `*_SHIFT_CLK`, and `*_CLK_ARES` entries are configuration/auxiliary resources, not interchangeable with core clocks.
