# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/shx3.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/shx3.h`
Compact pin/function namespace for SH-X3 parts: GPIO banks A-H, SCIF pins, local bus pins, DMAC signals, and interrupt lines. It is a minimal SoC descriptor used by pinctrl/board code; the risk is mostly enum-order coupling because there is no type separation between plain GPIOs and function selectors.
