# Research: sources/bpf-next/arch/x86/kernel/process_32.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/process_32.c`
- Purpose: 32-bit-specific task switch, register dump, and user-thread start code.
- Important symbols/config: `__show_regs()`, `release_thread()`, `start_thread()`, `__switch_to()`.
- Dependencies/integration: saves/restores `%gs`, loads TLS descriptors, updates SYSENTER state and `cpu_current_top_of_stack`, switches FPU and resctrl state, and calls shared `switch_to_extra()`.
- Risks: 32-bit segment handling is fragile by nature; comments explicitly avoid transient bad TLS/segment states around NMI/hypervisor exposure.
- Study notes: compare against `process_64.c` to isolate what remains architecture-unique on i386: `%gs` handling, vm86 interactions, and SYSENTER refresh.
