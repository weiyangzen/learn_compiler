# Research: sources/bpf-next/drivers/crypto/qce/dma.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/dma.c`
- Purpose: DMA channel acquisition, release, SG descriptor preparation, and helper SG-table copying for QCE.
- Important routines: `devm_qce_dma_request()`, `qce_sgtable_add()`, `qce_dma_prep_sgs()`, `qce_dma_issue_pending()`, `qce_dma_terminate_all()`.
- Dependencies: DMAengine, SG APIs, result buffer layout from `dma.h`.
- Integration role: shared transport layer used by ahash/skcipher/aead frontends and cleaned up via devm action.
- Risks/study notes: `qce_sgtable_add()` copies SG metadata into preallocated slots rather than chaining originals, so callers must size tables correctly; result buffer is allocated as one block with trailing ignore buffer.
