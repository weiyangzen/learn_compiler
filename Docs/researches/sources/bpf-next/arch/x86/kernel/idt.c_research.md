# Research: sources/bpf-next/arch/x86/kernel/idt.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/idt.c`
- Purpose: construction and activation of the x86 IDT, including early traps, default traps, APIC/sysvec entries, early handler arrays, and CPU-entry-area remapping.
- Important tables/macros: `early_idts[]`, `def_idts[]`, `ia32_idt[]`, `apic_idts[]`, `idt_table[]`, `idt_descr`, plus descriptor constructors `INTG`, `SYSG`, `ISTG`, `TSKG`.
- Setup stages: `idt_setup_early_handler()` installs generic early fault stubs; `idt_setup_early_traps()` and, on 64-bit, `idt_setup_early_pf()` provide progressively richer trap coverage; `idt_setup_traps()` installs standard exception gates; `idt_setup_apic_and_irq_gates()` fills device/APIC vectors, maps the IDT read-only into the CPU entry area, reloads it, and marks the page RO.
- Integration role: used before and after CPU entry areas/TSS are initialized; 64-bit defers the real #PF handler because early page-table construction still needs the boot-time fault path.
- Security angle: `idt_map_in_cea()` moves the live IDT to a fixed read-only CPU-entry-area alias to avoid address leaks via `sidt` and harden against stray writes.
- Study note: system-vector bookkeeping via `system_vectors` determines both gate installation and visibility in `/proc/interrupts`.
