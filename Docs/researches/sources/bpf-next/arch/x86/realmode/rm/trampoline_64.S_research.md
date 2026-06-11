# Research: sources/bpf-next/arch/x86/realmode/rm/trampoline_64.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_64.S`
Purpose: 64-bit AP trampoline supporting entry from real mode and direct 64-bit BIOS handoff, with optional SEV-ES alternate entry. Important symbols: `trampoline_start`, `sev_es_trampoline_start`, `startup_32`, `startup_64`, `trampoline_start64`, `pa_trampoline_compat`, `trampoline_pgd`, `trampoline_header` (`tr_start`, `tr_efer`, `tr_cr4`, `tr_flags`, `tr_lock`). Dependencies: `verify_cpu.S`, CR0/CR3/CR4/MSR_EFER, paging-mode transitions, SME/SEV flags, shared IDT data. Integration role: central AP bring-up path for x86_64, parameterized by C-side initialization of header fields and trampoline PGD. Risks/study notes: file explicitly forbids relocations in certain paths; locking protects shared realmode stack; TDX/SEV/LA57 compatibility logic makes this highly configuration-sensitive.
