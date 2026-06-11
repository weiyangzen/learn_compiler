# Research: sources/bpf-next/arch/arm/include/asm/ecard.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/ecard.h`
Purpose: bus/driver definitions for Acorn expansion cards. Key content includes manufacturer/product IDs, `struct expansion_card`, interrupt operation hooks, resource indexing, chunk-directory parsing, mapping/resource helpers, and `struct ecard_driver`. Depends on device/resource infrastructure and platform IRQ/FIQ wiring; this is the core ABI for the legacy `ecard` bus. Risks/study: lots of hardware-specific semantics are encoded in packed IDs and resource slots, and many fields are mutable driver-owned side channels (`irq_data`, `fiq_data`).
