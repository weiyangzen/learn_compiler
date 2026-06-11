# Research: sources/bpf-next/arch/arm64/include/asm/archrandom.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/archrandom.h`
- Purpose: arm64 hardware/randomness helper layer covering SMCCC TRNG probing plus RNDR/RNDRRS access.
- Important symbols/config: `smccc_probe_trng`, `__arm64_rndr`, `__arm64_rndrrs`, `__cpu_has_rng`, `arch_get_random_longs`, `arch_get_random_seed_longs`, `__early_cpu_has_rndr`. Dependencies include SMCCC, cpufeatures, and system capability finalization state. Risks/study notes: seed API prefers SMCCC TRNG semantics over RNDRRS; pre-finalization capability checks avoid cross-CPU scheduling issues by using `this_cpu_has_cap` in non-preemptible early contexts.
