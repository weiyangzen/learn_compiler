# Research: sources/bpf-next/arch/x86/kernel/head_64.S

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/head_64.S`
- Purpose: 64-bit low-level entry from bootloader/compressed kernel/trampoline, including CR3/page-table fixups, GDT/IDT setup, SME/SEV handling, AP bringup, and early exception stubs.
- Key entrypoints: `startup_64`, `secondary_startup_64`, `secondary_startup_64_no_verify`, `common_startup_64`, `soft_restart_cpu`, `vc_boot_ghcb`, `vc_no_ghcb`, and `early_idt_handler_array`.
- Boot flow: preserves boot params in `%r15`, clears GSBASE, installs temporary GDT/IDT, optionally enables SME, runs `verify_cpu`, computes relocation delta, fixes early page tables via `__pi___startup_64`, switches to `early_top_pgt`, and jumps to `common_startup_64`.
- AP/common startup: rebuilds CR4 with selective preservation, restores PGE, identifies CPU number/APIC ID for SMP, switches to per-CPU stacks and GDT/GSBASE, enables EFER.SCE/NX when appropriate, then calls `initial_code` (default `x86_64_start_kernel`).
- Data/layout role: defines `early_top_pgt`, `early_dynamic_pgts`, `init_top_pgt`, kernel/fixmap page-table hierarchy, `phys_base`, and `smpboot_control`; these are consumed heavily by `head64.c`.
- Risks/study notes: heavy interaction with SEV/TDX, APIC mode, PTI alignment, and unwind annotations; comments show many paths exist solely because identity mappings disappear very early.
