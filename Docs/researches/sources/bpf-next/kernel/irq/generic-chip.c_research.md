# Research: sources/bpf-next/kernel/irq/generic-chip.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/generic-chip.c`
Library for register-based irqchip implementations and irq-domain-backed generic chips: provides mask/unmask/ack/eoi/wake helpers, alloc/init/setup/remove flows for `irq_chip_generic`, and domain helpers like `irq_domain_alloc_generic_chips()` and `irq_map_generic_chip()`. It also tracks all generic chips in `gc_list` for suspend/resume/shutdown syscore callbacks. Integration spans MMIO access, irqdomain mapping, lockdep classes, PM, and driver-managed chip types; risks are cache/register coherency, correct bitmask math, and cleanup paths across partially initialized multi-chip domains.
