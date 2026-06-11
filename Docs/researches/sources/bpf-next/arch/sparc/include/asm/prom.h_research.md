# Research: sources/bpf-next/arch/sparc/include/asm/prom.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/prom.h`
Purpose: SPARC Open Firmware / device-tree support declarations. It exports node/property helpers, device-tree build/init routines, PROM-backed ioremap wrappers, IRQ translation setup, console device globals, and `struct of_irq_controller`; dependencies are Linux OF, procfs, locking, and irqdomain headers. Integration is early boot hardware discovery and OF-managed platform devices; risk is global mutable firmware state protected by `devtree_lock`/`of_set_property_mutex`.
