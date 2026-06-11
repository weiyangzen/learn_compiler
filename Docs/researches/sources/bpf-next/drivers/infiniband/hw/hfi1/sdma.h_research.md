# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.h

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.h`
- Purpose: exported SDMA API and descriptor/engine definitions used by verbs and other senders.
- Important symbols/config: descriptor bitfields (`SDMA_DESC0_*`, `SDMA_DESC1_*`), AHG constants/modes, `struct sdma_engine`, `struct sdma_vl_map`, and inline builders `sdma_txinit[_ahg]()`, `sdma_txadd_{page,daddr,kvaddr}()`, `sdma_build_ahg_descriptor()`, `sdma_engine_progress_schedule()`.
- Dependencies: `hfi.h`, `verbs.h`, `sdma_txreq.h`, DMA helpers, and engine implementation in `sdma.c`.
- Integration role: this is the contract layer between packet builders and the SDMA engine. Callers construct txreqs fragment-by-fragment here, then hand them to `sdma_send_txreq()`/`sdma_send_txlist()`.
- Risks/study notes: several “public” helpers encode non-obvious invariants: the descriptor generation field temporarily stores mapping type before hardware generation is injected, the last descriptor may be synthetic padding, and callbacks/context-release hooks may run in interrupt context.
