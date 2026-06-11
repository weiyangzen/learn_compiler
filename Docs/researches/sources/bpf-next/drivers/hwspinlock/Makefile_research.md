# Research: sources/bpf-next/drivers/hwspinlock/Makefile

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwspinlock/Makefile`
Build map for the hwspinlock subsystem. `hwspinlock_core.o` is always built under `CONFIG_HWSPINLOCK`, and each vendor driver object is keyed directly to its matching Kconfig symbol. Integration role is straightforward but important: it shows the framework is central and every backend is a thin module around it. No runtime logic here; study it mainly to understand object naming and config-to-binary mapping.
