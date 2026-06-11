# Research: sources/bpf-next/drivers/sh/intc/irqdomain.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/irqdomain.c`
- Purpose: IRQ-domain setup for SH INTC controllers, with a generic vector-to-hwirq translator.
- Key symbols/config: `intc_evt_xlate()` translates event vectors through `evt2irq()`; `intc_irq_domain_init()` chooses linear vs tree domains.
- Dependencies/integration: called from controller registration in [`core.c`](sources/bpf-next/drivers/sh/intc/core.c); relies on platform `evt2irq()` semantics.
- Risks: the linear-domain fast path only applies when IRQ numbering is dense and zero-based; otherwise the code falls back to the slower tree domain.
- Study notes: small but important for how platform exception vectors enter the generic IRQ core.
