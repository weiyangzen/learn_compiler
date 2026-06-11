# Research: sources/bpf-next/arch/x86/realmode/rm/trampoline_common.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_common.S`
Purpose: defines a minimal zeroed IDT descriptor used by both 32-bit and 64-bit trampoline code. Important symbol: `tr_idt`. Integration role: common fault-handling baseline during early AP transitions. Risks/study notes: intentionally sized to satisfy both 32-bit and 64-bit bootloader handoff expectations.
