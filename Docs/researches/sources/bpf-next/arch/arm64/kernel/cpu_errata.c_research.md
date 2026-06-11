# Research: sources/bpf-next/arch/arm64/kernel/cpu_errata.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/cpu_errata.c`
Purpose: arm64 CPU erratum detection and capability table for runtime mitigations and traps.

Important symbols/configuration: target-CPU override plumbing, MIDR/revidr matching helpers, many erratum-specific match lists and predicates, enable hooks like `cpu_enable_trap_ctr_access()` and `cpu_enable_impdef_pmuv3_traps()`, and the final `arm64_errata[]` capability table.

Dependencies/integration: deeply tied to cpufeature framework, MIDR tables, KVM/EL2 state, static keys, trap bits in SCTLR/HACR, and mitigation helpers declared elsewhere.

Risks/study notes: this file is policy-heavy. Some entries are `WEAK_LOCAL_CPU_FEATURE` to permit late CPUs with per-CPU workarounds, while others are system-wide or local errata. Target-implementation override support means matching can operate on supplied MIDRs rather than current hardware, which matters for tooling or staged detection flows.
