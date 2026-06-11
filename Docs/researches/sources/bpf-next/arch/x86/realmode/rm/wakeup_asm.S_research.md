# Research: sources/bpf-next/arch/x86/realmode/rm/wakeup_asm.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/wakeup_asm.S`
Purpose: ACPI wakeup realmode/protected-mode stub that normalizes segment state, validates headers, optionally runs C helpers, restores machine state, and jumps back into kernel resume code. Important symbols: `wakeup_header`, `wakeup_start`, `wakeup_gdt`, `.Lwakeup_idt`. Dependencies: `main()` from `wakemain.c`, realmode end signature, saved CR0/CR3/CR4/EFER/MISC_ENABLE values, trampoline on x86_64. Integration role: first code executed on S3 resume from firmware. Risks/study notes: must tolerate broken BIOS PM->RM transitions; mixes 16-bit and 32-bit state restoration; x86_32 and x86_64 resume diverge sharply.
