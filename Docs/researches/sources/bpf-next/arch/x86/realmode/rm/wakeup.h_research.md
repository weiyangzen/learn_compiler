# Research: sources/bpf-next/arch/x86/realmode/rm/wakeup.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/wakeup.h`
Purpose: C/asm contract for the ACPI wakeup header stored in the realmode image. Important symbols: `struct wakeup_header`, `WAKEUP_HEADER_SIGNATURE`, behavior-bit macros. Dependencies: exact packed layout must match `wakeup_asm.S`. Integration role: kernel fills resume state, wakeup code validates and consumes it. Risks/study notes: packed cross-language structs are ABI; field order cannot drift.
