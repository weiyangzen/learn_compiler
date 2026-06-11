# Research: sources/bpf-next/kernel/irq/debugfs.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/debugfs.c`
Per-IRQ debugfs introspection and injection: creates `/sys/kernel/debug/irq/irqs/<n>`, prints descriptor, `irq_data`, chip flags, masks, and domain hierarchy via `irq_debug_show()`, and supports a `"trigger"` write command that calls `irq_inject_interrupt()`. It also snapshots device names into `desc->dev_name` and initializes alongside domain debugfs. Risks are exposure/debug-only write behavior and memory ownership of copied device names, though usage is gated by `CONFIG_GENERIC_IRQ_DEBUGFS`.
