# Research: sources/bpf-next/arch/x86/realmode/rm/video-mode.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/video-mode.c`
Purpose: wrapper around `arch/x86/boot/video-mode.c` for mode selection logic during wakeup. Integration role: used when wakeup code restores video mode. Risks/study notes: linked ordering with other video objects matters per Makefile.
