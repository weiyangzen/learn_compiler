# Research: sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.h

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.h`
- Purpose: Shared IMSIC state declarations for early/platform code.
- Important symbols: `struct imsic_vector`, `struct imsic_local_priv`, `struct imsic_priv`; constants `IMSIC_IPI_ID` and `IMSIC_NR_IPI`; exported helpers for vector enable/move/sync and global setup.
- Dependencies/config: includes `riscv-imsic.h`, irqdomain, fwnode, and timer interfaces.
- Integration role: formalizes the cross-file contract for vector lifecycle and per-CPU synchronization.
- Risks: `imsic_vector_get_move()` exposes `move_prev`, so callers need to know which side of a move they are inspecting.
- Study notes: the header is small but clarifies the ownership model: global config + per-CPU local vector tables + matrix allocator.
