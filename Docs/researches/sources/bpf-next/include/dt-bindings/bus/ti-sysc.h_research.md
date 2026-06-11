# Research: sources/bpf-next/include/dt-bindings/bus/ti-sysc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/bus/ti-sysc.h`
Common TI SYSCONFIG bit definitions across OMAP/DRA7/PRUSS families, plus standard idle-mode enum values. It integrates into both DT-facing configuration and driver-side register programming; the main risk is family overlap, where similarly named bits are not interchangeable across all TI sysc variants.
