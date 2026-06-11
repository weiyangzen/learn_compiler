# Research: sources/bpf-next/arch/x86/include/asm/cpumask.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpumask.h`
- Purpose: x86-specialized cpumask helpers for very early/offline-safe CPU state queries.
- Important symbols: `setup_cpu_local_masks()`, `arch_cpu_online()`, `arch_cpumask_clear_cpu()`, `arch_cpu_is_offline()`.
- Dependencies/integration: uses `arch_test_bit`/`arch_clear_bit` on `cpu_online_mask`; comments call out NMI/MCE early use.
- Risks/study notes: `NR_CPUS == 1` compiles to trivial constants; these helpers avoid generic instrumentation overhead in sensitive paths.
