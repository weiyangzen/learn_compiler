# Research: sources/bpf-next/arch/arm64/include/asm/proc-fns.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/proc-fns.h`
Purpose: declarations for the lowest-level CPU idle/suspend/resume routines. Exposes `cpu_do_idle()`, `cpu_do_suspend()`, and `cpu_do_resume()`. Integration: these are assembly-facing arch hooks used by power-management and CPU bring-up code.
