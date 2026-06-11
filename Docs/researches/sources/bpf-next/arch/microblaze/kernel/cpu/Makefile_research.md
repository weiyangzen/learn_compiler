# Research: sources/bpf-next/arch/microblaze/kernel/cpu/Makefile

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/Makefile`
Build rules for CPU-support objects and `ccflags-y` injecting `CPU_MAJOR/MINOR/REV` from Kbuild variables. It ties configuration-time CPU versioning into C compilation; config mismatch is the main risk.
