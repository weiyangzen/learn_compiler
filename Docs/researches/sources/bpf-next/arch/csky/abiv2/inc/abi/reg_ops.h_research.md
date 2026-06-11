# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/reg_ops.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/reg_ops.h`
- Purpose: ABI v2 register-op helpers layered on generic `mfcr/mtcr`.
- Key symbols: `mfcr_hint()` returns `cr31`; `mfcr_ccr2()` returns `cr23`.
- Dependencies/integration: used by cache/MMU or CPU feature code.
- Risks: none locally, but values are hardware-semantic.
- Study notes: much thinner than the v1 version because generic ops suffice.
