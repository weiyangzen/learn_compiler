# Research: sources/bpf-next/arch/arm/include/asm/glue-proc.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/glue-proc.h`
Purpose: compile-time selection of CPU-specific core operations. It determines `CPU_NAME`/`MULTI_CPU` from a long list of CPU configs and, in single-CPU-model builds, aliases generic hooks like `cpu_proc_init`, `cpu_reset`, `cpu_do_idle`, `cpu_set_pte_ext`, and suspend/resume helpers to CPU-specific symbols. Integration role is central glue between generic ARM code and per-CPU assembly routines. Risks/study: ARMv7 forces `MULTI_CPU` even in some narrower cases because suspend/resume differs across cores.
