# Research: sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-a4-reset.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-a4-reset.h`
Purpose: numeric reset-line binding constants for the Amlogic A4 DTS world. These `RESET_*` macros are consumed by reset-controller phandles and form a stable numeric contract, so the main risk is off-by-one or renumbering regressions rather than algorithmic behavior.
