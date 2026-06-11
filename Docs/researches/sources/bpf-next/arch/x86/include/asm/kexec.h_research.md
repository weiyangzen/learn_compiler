# Research: sources/bpf-next/arch/x86/include/asm/kexec.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kexec.h`
Defines x86 kexec constants, control-page limits, crash register capture, relocation entrypoint signatures, arch-specific `kimage_arch` page-table bookkeeping, and various x86_64 kexec/crash hooks. It is the main x86 kexec ABI/control header; study `crash_setup_regs()`, physical memory limits, and the exact struct/order contracts shared with relocation and purgatory assembly.
