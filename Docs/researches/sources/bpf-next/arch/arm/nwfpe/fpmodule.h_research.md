# Research: sources/bpf-next/arch/arm/nwfpe/fpmodule.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpmodule.h`
Purpose: small register-number constant header used by NWFPE support code when indexing saved ARM register state. Important symbols: `REG_PC`, `REG_LR`, `REG_R0`...`REG_ORIG_R0`. Dependencies/integration: consumed with helper inlines/macros outside this prompt. Risks/study notes: it contains a duplicated `#define REG_R9 9`, harmless but a sign this header is legacy.
