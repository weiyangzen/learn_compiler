# Research: sources/bpf-next/arch/arm64/kernel/suspend.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/suspend.c`
Purpose: high-level suspend orchestration around the low-level assembly path. Key symbols are `sleep_save_stash`, `cpu_suspend_set_dbg_restorer()`, `__cpu_suspend_exit()`, `cpu_suspend()`, and `cpu_suspend_init()`; the code allocates the stash array sized by `mpidr_hash_size()`, disables graph tracing and debug-sensitive state across the suspend finisher, and restores MTE/CnP/DIT/PAN/debug/spectre/SME/PAuth state on resume. Dependencies include the assembly entry/exit helpers, cpuidle IRQ-context save/restore, alternatives finalization, feature-specific restore hooks, and early initcall registration. Risks are sequencing-related: suspend is forbidden before alternatives are finalized, the finisher’s return contract is nonstandard, and restore correctness depends on feature hooks running before debug exceptions are re-enabled.
