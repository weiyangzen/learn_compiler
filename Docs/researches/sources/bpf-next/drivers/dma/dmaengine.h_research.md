# Research: sources/bpf-next/drivers/dma/dmaengine.h

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/dmaengine.h`
- Purpose: Private helper header for DMAengine drivers, not clients.
- Key symbols/config: inline cookie lifecycle (`dma_cookie_init()`, `dma_cookie_assign()`, `dma_cookie_complete()`, `dma_cookie_status()`), callback extraction/invocation helpers, residue/in-flight setters, and `dma_get_slave_channel()`/`dma_get_any_slave_channel()` declarations.
- Dependencies/integration/risk: heavily used by driver implementations in this manifest to standardize cookie progression and callback behavior; study note is that locking is explicitly the driver’s responsibility for cookie assignment/completion, so misuse here produces silent status corruption rather than compile-time errors.
