# Research: sources/bpf-next/arch/arm/nwfpe/single_cpdo.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/single_cpdo.c`
Purpose: single-precision CPDO arithmetic dispatcher for NWFPE. Important symbols: `dyadic_single[]`, `monadic_single[]`, sign/abs/reverse helpers, and `SingleCPDO`. Dependencies/integration: uses FPA11 single-register state, opcode decode helpers, and SoftFloat single-precision ops. Risks/study notes: only accepts source operands already typed as single unless `Fm` is a constant; precision promotion happens in `fpa11_cpdo.c`, not here.
