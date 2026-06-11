# Research: sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.h

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-main.h`
- Purpose: Shared APLIC private data and common helper prototypes for direct/MSI backends.
- Important symbols: `struct aplic_priv` is the central per-instance state; `struct aplic_saved_regs`/`struct aplic_src_ctrl` define persisted register snapshots; `struct aplic_msicfg` captures outgoing MSI address layout details.
- Dependencies/config: depends on generic device/irqdomain/fwnode headers and optionally `CONFIG_RISCV_APLIC_MSI` for `aplic_msi_setup()`.
- Integration role: establishes the boundary between mode-independent core logic and backend-specific code.
- Risks: saved source array size is `(nr_irqs + 1)` in callers because enable bits are saved in 32-source chunks including the terminal partial chunk.
- Study notes: useful as a map of what state is shared across APLIC files.
