# Research: sources/bpf-next/arch/arm64/include/asm/traps.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/traps.h`
Purpose: trap/fault helper declarations plus some inline syndrome handling. It exposes signal-injection helpers, BRK handlers, entry-text membership tests, RAS SError classification/severity logic, and `arm64_mops_reset_regs()` which reconstructs register state after MOPS faults based on ESR bits. Risks: `arm64_is_ras_serror()` warns if preemptible, and the MOPS register-rewrite path is architecturally delicate because it mutates GPRs and `pc` differently for copy/set, option A/B, forward/backward, and prologue/epilogue cases.
