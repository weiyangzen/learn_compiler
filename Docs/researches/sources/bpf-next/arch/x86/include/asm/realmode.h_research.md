# Research: sources/bpf-next/arch/x86/include/asm/realmode.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/realmode.h`
- Describes real-mode/trampoline metadata: `real_mode_header`, `trampoline_header`, trampoline blob pointers, setup globals, and allocation helpers like `real_mode_size_needed()`.
- Used by SMP bring-up, ACPI wake, reboot, SEV-ES wakeup, and early boot relocation. Risks are hard layout coupling to `realmode/rm/*.S`, config-sensitive field presence, and the physical/virtual translation assumptions in `set_real_mode_mem()`.
