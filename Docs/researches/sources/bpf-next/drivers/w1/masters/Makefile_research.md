# Research: sources/bpf-next/drivers/w1/masters/Makefile

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/masters/Makefile`
Purpose: build rules for W1 master drivers.

Important symbols/configuration: each `CONFIG_*` maps to one object, including `amd_axi_w1.o`, `ds2482.o`, `ds2490.o`, `matrox_w1.o`, `mxc_w1.o`, `omap_hdq.o`, `sgi_w1.o`, `w1-gpio.o`, `w1-uart.o`.

Dependencies: per-driver Kconfig symbols.

Integration role: straightforward mapping from configuration to compiled transport backends.

Risks: none beyond build composition.

Study notes: confirms module/object naming used by Kconfig help text.
