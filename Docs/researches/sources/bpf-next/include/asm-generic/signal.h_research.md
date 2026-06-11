# Research: sources/bpf-next/include/asm-generic/signal.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/signal.h`
- Purpose: generic signal header wrapper adding arch sigcontext include.
- Key symbols: includes UAPI signal definitions and `asm/sigcontext.h`, undefines `__HAVE_ARCH_SIG_BITOPS`.
- Dependencies/integration: used by signal handling and ABI-facing code.
- Risks/study notes: this file mostly shapes include ordering and feature selection; actual signal layout comes from included headers.
