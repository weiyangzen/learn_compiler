# Research: sources/bpf-next/arch/sh/include/asm/dmabrg.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/dmabrg.h`
- Purpose/key symbols: Minimal SH7760 DMABRG bridge interface for USB/audio DMA-related IRQ sources. Exposes numbered IRQ source IDs and request/free helpers.
- Dependencies/integration/risks: Integration is via out-of-line `dmabrg_request_irq()`/`dmabrg_free_irq()` handlers only. Risk is that the callback signature is nonstandard (`void (*)(void *)`), so adapter code must match this ABI exactly.
