# Research: sources/bpf-next/arch/microblaze/include/asm/Kbuild

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/Kbuild`
Purpose: header generation/export metadata for MicroBlaze asm headers. It requests generated `syscall_table.h` and aliases many asm headers to generic implementations (`cmpxchg.h`, `extable.h`, `tlb.h`, etc.). Integration role: controls exported UAPI/kernel header surface.
