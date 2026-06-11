# Research: sources/bpf-next/arch/arm/mach-mvebu/pmsu.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/pmsu.h`
Purpose: PMSU interface header for machine code. Important symbols: prototypes for boot-address workaround, idle-exit, resume path, and suspend helpers. Integration role: minimal shared ABI between platform C code and low-level suspend/SMP code. Risks/study notes: declares `armada_xp_boot_cpu()` but no definition is visible in this subset, so consumers must exist elsewhere.
