# Research: sources/bpf-next/arch/arm/nwfpe/extended_cpdo.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/extended_cpdo.c`
Purpose: extended-precision (80-bit) CPDO arithmetic dispatcher when `CONFIG_FPE_NWFPE_XP` is enabled. Important symbols: `dyadic_extended[]`, `monadic_extended[]`, sign/abs/reverse op helpers, and `ExtendedCPDO`. Dependencies/integration: uses `floatx80` SoftFloat operations and FPA11 register typing. Risks/study notes: only built for XP mode; behavior mirrors single/double dispatchers, so consistency across precisions is a useful review angle.
