# Research: sources/bpf-next/arch/sh/kernel/cpu/irq/ipr.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/irq/ipr.c`
Implements IPR-based IRQ masking/unmasking and controller registration. `register_ipr_controller()` allocates descriptors, binds `handle_level_irq`, and clears priority bits in the right IPR register/shift; integration depends on `struct ipr_desc/ipr_data` tables being correct, since bad offsets or shifts directly corrupt priority registers.
