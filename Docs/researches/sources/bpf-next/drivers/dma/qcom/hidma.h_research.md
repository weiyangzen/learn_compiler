# Research: sources/bpf-next/drivers/dma/qcom/hidma.h

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma.h`
- Purpose: shared ABI/internal header for HIDMA channel driver, low-level engine, and debug helpers.
- Important symbols/configuration: TRE layout constants (`HIDMA_TRE_*_IDX`, `HIDMA_TRE_SIZE`), transaction types `HIDMA_TRE_MEMCPY`/`MEMSET`, and core structs `hidma_tre`, `hidma_lldev`, `hidma_desc`, `hidma_chan`, `hidma_dev`.
- Dependencies: DMAEngine types, IRQ types, KFIFO, low-level register programming performed in `hidma_ll.c`.
- Integration role: `hidma_tre` is the software shadow of one hardware TRE plus callback metadata; `hidma_lldev` owns coherent TRE/EVRE rings, pending-TRE tracking, and completion handoff FIFO; `hidma_dev` wraps DMAEngine-facing state plus debug/sysfs hooks.
- Risks: this header exposes many mutable fields across files, so invariants are implicit rather than type-enforced; `tre_local` stores one extra word beyond nominal TRE size, suggesting alignment/slack handling that callers must preserve.
- Study notes: nearly all cross-file contracts are function-based (`hidma_ll_request`, `hidma_ll_setup`, IRQ handlers, cleanup/debug entry points), so this header is the key map for the HIDMA subsystem split.
