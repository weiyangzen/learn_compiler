# Research: sources/bpf-next/kernel/irq/Makefile

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/Makefile`
Build composition for generic IRQ core: always builds descriptor/flow/chip/request support, and conditionally adds domain, simulator, MSI, IPI, affinity, debugfs, matrix, power-management, and KUnit pieces according to Kconfig. It is the concrete integration map for this directory, showing which implementation files are optional and which are always part of the core IRQ subsystem.
