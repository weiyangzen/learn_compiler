# Research: sources/bpf-next/drivers/pnp/Makefile

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/Makefile`
Purpose: object list for the core PnP subsystem. Important build ordering: `system.o` is deliberately appended after `pnpacpi/` and `pnpbios/` with a comment explaining `pnp_system_init` ordering. Integration role: always builds the core archive and conditionally recurses into protocol subdirectories.
