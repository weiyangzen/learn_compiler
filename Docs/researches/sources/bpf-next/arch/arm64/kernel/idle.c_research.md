# Research: sources/bpf-next/arch/arm64/kernel/idle.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/idle.c`
Purpose: default low-level idle path with IRQ-priority-masking save/restore around `wfi`. Important symbols are `cpu_do_idle()` and `arch_cpu_idle()`. Dependencies are `arm_cpuidle_save_irq_context()` / restore helpers and system priority masking support. Integration role: this is the architecture fallback idle entry used by cpuidle/core idle code. Risks are small but correctness depends on preserving PMR/interrupt wake semantics on systems using IRQ priority masking. Study notes: the key detail is the context save/restore around `wfi`, not the `wfi` itself.
