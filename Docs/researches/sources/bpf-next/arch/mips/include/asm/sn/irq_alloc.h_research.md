# Research: sources/bpf-next/arch/mips/include/asm/sn/irq_alloc.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/irq_alloc.h`
- Purpose: tiny data carrier for SGI SN IRQ allocation requests.
- Important symbols: `struct irq_alloc_info` with controller pointer, NASID, and pin.
- Integration: likely passed between irqdomain/allocator code and platform-specific interrupt routing logic.
- Risks/study notes: depends on `nasid_t` being visible before inclusion; this file itself does not include the defining header.
