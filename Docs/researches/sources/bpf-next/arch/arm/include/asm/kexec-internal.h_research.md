# Research: sources/bpf-next/arch/arm/include/asm/kexec-internal.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kexec-internal.h`
Purpose: private relocation metadata for ARM kexec. `struct kexec_relocate_data` carries start address, indirection page, machine type, and `r2` parameter. Integration role is handoff between kexec loader and relocate code. Risk/study: field meanings are boot-protocol-sensitive.
