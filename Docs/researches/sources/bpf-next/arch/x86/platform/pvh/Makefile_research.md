# Research: sources/bpf-next/arch/x86/platform/pvh/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/pvh/Makefile`
Kbuild for PVH boot support; marks `head.o` as non-standard and disables KASAN for this subdir. Integration note: both `enlighten.o` and the assembly entry stub are required under `CONFIG_PVH`.
