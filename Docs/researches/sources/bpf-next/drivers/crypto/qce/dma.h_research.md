# Research: sources/bpf-next/drivers/crypto/qce/dma.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/dma.h`
- Purpose: DMA-related constants, result-dump ABI, and function declarations for QCE.
- Important symbols: `QCE_BAM_BURST_SIZE`, `struct qce_result_dump` register dump layout, `QCE_RESULT_BUF_SZ`, and `struct qce_dma_data` holding rx/tx channels plus shared result/ignore buffers.
- Dependencies/integration: shared by `core.c`, algorithm modules, and `common.c`.
- Risks/study notes: result-dump struct is part of the hardware/software contract; field order matters because frontends read IVs, auth counts, and status directly from DMA memory.
