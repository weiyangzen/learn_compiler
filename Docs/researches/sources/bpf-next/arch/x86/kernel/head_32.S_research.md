# Research: sources/bpf-next/arch/x86/kernel/head_32.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/head_32.S`
- Purpose: 32-bit low-level boot entry for BSP and APs, covering segment setup, BSS clearing, early boot param copy, page-table activation, CPU feature probing, GDT/IDT bootstrap, and early exception handlers.
- Key entrypoints/symbols: `startup_32`, `startup_32_smp`, `early_idt_handler_array`, `early_ignore_irq`, `initial_page_table`/`initial_pg_pmd`, `swapper_pg_dir`, `boot_gdt`, `early_gdt_descr`, and `initial_code`.
- Boot responsibilities: copies boot params/command line before building early page tables, enables CR4 features and NX when available, switches from physical to virtual stack, seeds `new_cpu_data`, reloads a proper GDT, and finally calls through `initial_code` (default `i386_start_kernel`).
- Early fault path: `early_idt_handler_array` normalizes exception frames and funnels to `early_fixup_exception`; `early_ignore_irq` logs unexpected interrupts if printk is available.
- Configuration sensitivity: PAE/PTI/XEN/OLPC all affect layout or behavior; large data blocks define the initial page tables used during the very first paging switch.
- Risk/study note: this is pre-C-runtime code, so all memory references and segment assumptions are deliberate and easy to break.
