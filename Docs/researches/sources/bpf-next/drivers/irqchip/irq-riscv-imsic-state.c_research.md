# Research: sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-imsic-state.c`
- Purpose: Core IMSIC state management: global config parsing, per-CPU vector tables, CSR access, dirty-state synchronization, vector moves, and MMIO layout discovery.
- Important symbols: global `imsic`; CSR helpers `imsic_csr_{read,write,set,clear}`; `__imsic_local_sync()` is the heart of enable/move propagation; `imsic_setup_state()` parses DT/ACPI, maps MMIO windows, builds per-CPU local configs, and initializes the irq-matrix allocator.
- Dependencies/config: RISC-V AIA CSR support, DT/ACPI firmware parsing, per-CPU data, timers for deferred sync, irq matrix allocator, optional SMP move handling.
- Integration role: everything else in the IMSIC stack depends on this file’s discovered topology and vector bookkeeping.
- Risks: only one IMSIC instance is supported; MMIO hole handling is manual and easy to misread; vector move synchronization must preserve pending interrupts across CPU migration, so `move_next/move_prev` handling is delicate.
- Study notes: if you need to understand IMSIC correctness, study `__imsic_local_sync()` and `imsic_setup_state()` first.
