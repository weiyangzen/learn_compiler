# Research: sources/bpf-next/arch/x86/include/asm/e820/api.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/e820/api.h`
- Purpose: public API for x86 E820 memory map management.
- Important symbols: global tables `e820_table`, `_kexec`, `_firmware`; query/update functions `e820__mapped_*`, `e820__range_*`, `e820__update_table()`, RAM-end helpers, memblock reservation/setup, memory-setup and PCI-gap helpers, `is_ISA_range()`.
- Dependencies/integration: used by early boot memory discovery, memblock, kexec, hibernation/nosave, and resource reservation.
- Risks/study notes: table mutation and deduplication are centralized here; callers should distinguish raw firmware table vs normalized table.
