# Research: sources/bpf-next/arch/mips/kernel/mips-mt-fpaff.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mips-mt-fpaff.c`
Purpose: MIPS MT-specific FPU affinity policy and syscall wrappers that combine user-requested affinity with FPU-capable CPU masks.

Key symbols/configuration: global `mt_fpu_cpumask`, boot param `fpaff=`, threshold `mt_fpemul_threshold`, wrappers `mipsmt_sys_sched_setaffinity()` and `mipsmt_sys_sched_getaffinity()`, plus init `mt_fp_affinity_init()`.

Dependencies/integration: interacts with scheduler affinity APIs, task credentials/security hooks, cpusets, `TIF_FPUBOUND`, and per-thread `user_cpus_allowed`.

Risks/study notes: the visible `copy_from_user(&new_mask, ...)` before `alloc_cpumask_var(&new_mask, ...)` is notable and worth re-checking in full context because `cpumask_var_t` handling is subtle. Affinity logic retries if cpusets changed concurrently, preserving scheduler consistency.
