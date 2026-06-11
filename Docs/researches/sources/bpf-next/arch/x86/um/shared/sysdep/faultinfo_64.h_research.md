# Research: sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/faultinfo_64.h`
Purpose: 64-bit counterpart of `faultinfo_32.h`. Important differences: `PTRACE_FULL_FAULTINFO 1`, 64-bit inline asm in `___backtrack_faulted`. Integration role: same as 32-bit. Risks/study notes: host ptrace is expected to provide full fault info on x86_64.
