# Research: sources/bpf-next/arch/x86/include/asm/desc.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/desc.h`
- Purpose: high-level descriptor-table management for GDT/LDT/IDT/TSS.
- Important symbols: `fill_ldt()`, `struct gdt_page`, `get_cpu_gdt_rw/ro()`, `pack_gate()`, `native_write_*_entry()`, `set_tssldt_descriptor()`, `set_tss_desc()`, `native_set_ldt()`, `native_load_gdt/idt`, `native_load_tr_desc()`, `force_reload_TR()`, `refresh_tss_limit()`, `invalidate_tss_limit()`, `init_idt_data()`, `idt_init_desc()`.
- Dependencies/integration: deeply tied to `desc_defs.h`, CPU entry area, per-CPU GDT pages, paravirt hooks, TIF_IO_BITMAP, and early IDT setup.
- Risks/study notes: x86-64 read-only GDT remapping forces special `LTR` handling; TSS limit caching and invalidation are subtle and security-relevant for IO bitmap enforcement.
