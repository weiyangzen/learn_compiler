# Research: sources/bpf-next/arch/powerpc/boot/microwatt.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/microwatt.c`
Purpose: minimal Microwatt platform init. Key symbols: `platform_init()`, inline `mtmsrd` to disable interrupts and clear `MSR_RI`. Dependencies: allocator, FDT init, serial console. Role: prepares a safe state before vectors get overwritten, then uses fixed 16 MiB RAM sizing. Risks/study: very hardware-specific interrupt/MSR handling.
