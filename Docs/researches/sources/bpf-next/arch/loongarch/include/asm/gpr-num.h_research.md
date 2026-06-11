# Research: sources/bpf-next/arch/loongarch/include/asm/gpr-num.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/gpr-num.h`
Provides assembler-time and inline-asm string definitions for mapping GPR ABI names to numeric register IDs. It covers raw `$rN` names plus ABI aliases (`$ra`, `$sp`, `$a*`, `$t*`, `$s*`, `$fp`). Integration is macro metaprogramming for assembly and embedded asm blocks.
