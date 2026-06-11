# Research: sources/bpf-next/arch/x86/realmode/rm/reboot.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/reboot.S`
Purpose: implements BIOS/APM reboot by transitioning from protected/long mode back to real mode and jumping to firmware reset vectors. Important symbols: `machine_real_restart_asm`, `machine_real_restart_idt`, `machine_real_restart_gdt`, `machine_real_restart_asm16`. Dependencies: CR0/CR3/MSR_EFER manipulation, GDT/IDT descriptors, `LJMPW_RM`, x86_64 trampoline GDT selector constants. Integration role: exported through the realmode header for kernel reboot paths. Risks/study notes: this is fragile mode-transition code; ordering around disabling paging and far jumps is architecturally required, and x86_64 must explicitly clear long mode state.
