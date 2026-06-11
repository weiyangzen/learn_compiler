# Research: sources/bpf-next/drivers/connector/Makefile

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/connector/Makefile`
Kbuild glue for the connector subsystem. It builds `cn.o` from `cn_queue.o` and `connector.o` under `CONFIG_CONNECTOR`, and `cn_proc.o` under `CONFIG_PROC_EVENTS`. Integration role is simple composition of the core connector transport and the optional process-event publisher. Study note: `cn_proc.c` is intentionally split so process events can be omitted even when generic connector support exists.
