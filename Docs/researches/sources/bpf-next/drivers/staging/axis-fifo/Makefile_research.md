# Research: sources/bpf-next/drivers/staging/axis-fifo/Makefile

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/axis-fifo/Makefile`
Single-object kbuild file that builds `axis-fifo.o` when `CONFIG_XIL_AXIS_FIFO` is enabled. It is the minimal bridge between the Kconfig symbol and the implementation file. No further dependencies beyond kbuild.
