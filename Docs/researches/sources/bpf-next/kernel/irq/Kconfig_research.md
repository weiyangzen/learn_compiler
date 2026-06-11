# Research: sources/bpf-next/kernel/irq/Kconfig

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/Kconfig`
IRQ subsystem configuration surface: toggles core capabilities (`IRQ_DOMAIN`, `GENERIC_IRQ_CHIP`, `GENERIC_MSI_IRQ`, `GENERIC_PENDING_IRQ`, `GENERIC_IRQ_DEBUGFS`, `IRQ_SIM`, `IRQ_KUNIT_TEST`, etc.) and encodes dependencies like `SMP`, `DEBUG_FS`, and `SPARSE_IRQ`. It defines which generic IRQ features architectures or test builds can opt into, and controls which objects in `kernel/irq/Makefile` compile. Study note: many C paths in this subset are heavily `#ifdef`-gated by these symbols, especially affinity, hierarchy, debugfs, hotplug, and tests.
