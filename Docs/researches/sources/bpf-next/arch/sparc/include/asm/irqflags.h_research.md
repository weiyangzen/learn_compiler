# Research: sources/bpf-next/arch/sparc/include/asm/irqflags.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irqflags.h`
- Purpose: wrapper selecting width-specific local IRQ flag helpers.
- Key symbols/config: width-dispatch only.
- Dependencies/integration: included by generic IRQ save/restore macros.
- Risks/study notes: semantics differ materially between PSR-based sparc32 and PIL-based sparc64.
