# Research: sources/bpf-next/arch/arm64/include/asm/hardirq.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/hardirq.h`
Purpose: hardirq/NMI arch helpers, including EL2-specific nested-NMI context tracking. Key symbols: `struct nmi_ctx`, per-CPU `nmi_contexts`, `arch_nmi_enter/exit`, `ack_bad_irq()`. Depends on HCR_EL2 access, hyp-mode detection, barriers, and generic hardirq infrastructure; integrates with IRQ/NMI entry code when the kernel runs in hyp mode. Risks/study: the `cnt/hcr` ordering is manually barrier-protected and easy to get wrong if modified.
