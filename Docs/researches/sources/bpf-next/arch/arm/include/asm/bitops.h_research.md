# Research: sources/bpf-next/arch/arm/include/asm/bitops.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/bitops.h`
Purpose: ARM bit-operation backend. Important pieces are IRQ-masked `____atomic_*` helpers, external assembly helpers like `_set_bit` and endian-specific `_find_*_bit_{le,be}`, plus config-dependent selection between constant inline paths and assembly paths. Depends on `irqflags`, barriers, and generic bitops headers; it underpins generic bit manipulation, scheduler bitmap helpers, and ext2 little-endian bit operations. Risks/study: endian semantics are explicitly nontrivial, and non-SMP builds may use local IRQ masking instead of full inter-CPU atomicity.
