# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/reg_ops.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/reg_ops.h`
- Purpose: ABI v1 wrappers for coprocessor register read/write instructions.
- Key symbols: macros `cprcr`, `cpwcr`; helpers `mfcr_hint()`, `mfcr_ccr2()`.
- Dependencies/integration: used heavily by MMU and low-level headers.
- Risks: macro stringification requires exact register token spelling.
- Study notes: `mfcr_ccr2()` returning `0` is an ABI-v1 distinction.
