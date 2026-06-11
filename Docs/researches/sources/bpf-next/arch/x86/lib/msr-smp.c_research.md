# Research: sources/bpf-next/arch/x86/lib/msr-smp.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/msr-smp.c`
- Purpose: SMP wrappers for reading/writing x86 MSRs on one CPU or a CPU mask, plus slower fault-tolerant variants.
- Important symbols: `rdmsr_on_cpu()`, `wrmsr_on_cpu()`, `rdmsr_on_cpus()`, `wrmsr_on_cpus()`, safe variants using `rdmsr_safe*`/`wrmsr_safe*`, and `struct msr_info_completion` for async completion.
- Dependencies/integration: Relies on `smp_call_function_single*()`, `smp_call_function_many()`, per-CPU `struct msr`, and low-level `rdmsr`/`wrmsr` helpers from `asm/msr.h`. Exports a public arch helper surface used by other kernel subsystems.
- Risks/study notes: Safe and unsafe paths have different error contracts; single-CPU async read uses completion because the callback must publish fault status. Multi-CPU helper executes locally first via `get_cpu()` and then dispatches to others, so correctness depends on kernel SMP callback semantics.
