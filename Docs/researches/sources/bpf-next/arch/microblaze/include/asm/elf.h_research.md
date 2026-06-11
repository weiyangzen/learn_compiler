# Research: sources/bpf-next/arch/microblaze/include/asm/elf.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/elf.h`
Purpose: MicroBlaze ELF personality wiring. Most register-set macros are placeholders guarded by `__uClinux__`; the concrete behavior here is `SET_PERSONALITY(ex)` forcing `PER_LINUX_32BIT`. Study note: this header is intentionally sparse and leans on `uapi/asm/elf.h`.
