# Research: sources/bpf-next/arch/x86/boot/pm.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/pm.c`
Prepares the machine for the real-mode to protected-mode transition: optional `realmode_swtch` callback, A20 enable, PIC masking, coprocessor reset, null IDT, aligned GDT, and final jump via `protected_mode_jump()`. It depends on `boot_params.hdr`, low-level I/O, and descriptor macros; study focus is the hardware quiescing sequence and legacy BIOS/NMI handling before flipping modes.
