# Research: sources/bpf-next/include/dt-bindings/clock/am3.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/am3.h`
AM3 clockctrl index macros derived from PRCM register offsets, organized by clock domain (`l4ls`, `l3s`, `l3`, `wkup`, etc.). It integrates as a shared indexing scheme between TI clockctrl drivers and DT data; the main risk is that these are offset-derived IDs, so using the wrong base-domain macro silently computes the wrong index.
