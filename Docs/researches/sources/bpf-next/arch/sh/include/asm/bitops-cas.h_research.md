# Research: sources/bpf-next/arch/sh/include/asm/bitops-cas.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/bitops-cas.h`
Purpose: bit operations implemented via `cas.l` compare-and-swap loops, plus non-atomic generic helpers. Key symbols: `__bo_cas()`, `set_bit`, `clear_bit`, `change_bit`, `test_and_*`. Dependencies/integration: used for J2 SMP CAS-capable systems. Study note: operates on 32-bit words only and adjusts base pointer by `nr >> 5`.
