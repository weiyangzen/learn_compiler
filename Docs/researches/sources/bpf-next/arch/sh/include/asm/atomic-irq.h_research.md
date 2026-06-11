# Research: sources/bpf-next/arch/sh/include/asm/atomic-irq.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/atomic-irq.h`
Purpose: fallback atomic ops implemented by disabling local IRQs. Key symbols: macro-generated add/sub/and/or/xor ops and fetch/return forms. Dependencies/integration: used when neither GUSA nor SH4A LLSC is selected. Risks/study notes: atomicity is only local-CPU interrupt exclusion, so scalability differs sharply from LLSC/CAS paths.
