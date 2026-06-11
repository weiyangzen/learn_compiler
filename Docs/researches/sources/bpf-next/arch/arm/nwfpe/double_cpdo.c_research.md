# Research: sources/bpf-next/arch/arm/nwfpe/double_cpdo.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/double_cpdo.c`
Purpose: double-precision CPDO arithmetic dispatcher for NWFPE. Important symbols: `dyadic_double[]`, `monadic_double[]`, local helpers `float64_rsf`, `float64_rdv`, sign/abs wrappers, and `DoubleCPDO`. Dependencies/integration: consumes decoded opcode fields from `fpopcode.h`, register state from `FPA11`, and SoftFloat double helpers. Risks/study notes: only implements a subset of architectural math ops; deprecated transcendental entry points are declared but not wired here.
