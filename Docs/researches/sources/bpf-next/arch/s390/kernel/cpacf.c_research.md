# Research: sources/bpf-next/arch/s390/kernel/cpacf.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/cpacf.c`
- Exposes CPACF capability data through sysfs binary attributes under a `cpacf` attribute group on the CPU bus root.
- The `CPACF_QUERY` and `CPACF_QAI` macros generate raw read handlers for many instructions (`KM`, `KMC`, `KIMD`, `KMA`, `KDSA`, etc.); dependencies are the CPU subsystem, sysfs, and `asm/cpacf.h`. Integration role is introspection only: userspace reads hardware capability bitmasks/auth-info blobs directly.
