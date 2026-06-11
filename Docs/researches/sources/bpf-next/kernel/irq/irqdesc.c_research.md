# Research: sources/bpf-next/kernel/irq/irqdesc.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/irqdesc.c`
IRQ descriptor allocation, lookup, and statistics core: initializes default descriptors, manages sparse IRQ storage in a Maple Tree (or static arrays without `CONFIG_SPARSE_IRQ`), allocates/free descriptors and cpumasks, wires sysfs/debugfs/proc registration, and exposes entry points like `generic_handle_irq()`, `generic_handle_domain_irq()`, `__irq_alloc_descs()`, and `kstat_*()` accessors. Important internal pieces are `desc_set_defaults()`, `init_desc()`, RCU-delayed free for sparse descriptors, affinity initialization, and demux redirection support under SMP. This is the allocator/state root for the entire IRQ subsystem; risks are lifecycle complexity across sparse/static builds and the need to keep descriptor visibility, statistics, and teardown synchronized across RCU, sysfs, debugfs, and concurrent handlers.
