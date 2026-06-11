# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/sdma_txreq.h

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma_txreq.h`
- Purpose: defines the per-packet SDMA request object and per-fragment canonical descriptor.
- Important symbols: `struct sdma_desc` stores raw qwords plus optional `pinning_ctx` and `ctx_put`; `struct sdma_txreq` tracks descriptor storage, coalescing buffer, outstanding byte count, callback, and flags; status codes `SDMA_TXREQ_S_*` and flags including `SDMA_TXREQ_F_AHG_COPY`, `SDMA_TXREQ_F_USE_AHG`, `SDMA_TXREQ_F_VIP`.
- Dependencies: list primitives and the inline builder/submit code in `sdma.h`/`sdma.c`.
- Integration role: all higher-level send paths embed or allocate this struct, usually as the first member of a larger transport-specific object.
- Risks/study notes: default inline storage is small (`NUM_DESC == 6`) and relies on extension/coalescing paths for larger packets; `ctx_put` must not sleep; `sdma_txreq_built()` only tests `num_desc`, so partially built txreqs are still “built” by that definition.
