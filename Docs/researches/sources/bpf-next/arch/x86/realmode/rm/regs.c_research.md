# Research: sources/bpf-next/arch/x86/realmode/rm/regs.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/regs.c`
Purpose: wrapper around `arch/x86/boot/regs.c`. Integration role: reuses boot register helper code in the realmode payload. Risks/study notes: all semantics live in the included boot source.
