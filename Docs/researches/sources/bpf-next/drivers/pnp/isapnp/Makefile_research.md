# Research: sources/bpf-next/drivers/pnp/isapnp/Makefile

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/isapnp/Makefile`
Purpose: build glue for ISA PnP. It always builds `core.o` and `compat.o`, and adds `proc.o` only with `CONFIG_PROC_FS`. Integration role: separate protocol implementation under the main PnP subsystem.
