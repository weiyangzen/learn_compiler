# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.h

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.h`
- Purpose: shared CM/TCP-control definitions and helpers for `chtls`.
- Important symbols: TCB field macros (`TCB_ULP_*`, `TF_TLS_*`, `TF_RX_QUIESCE_*`), TX header sizing macros (`TX_HEADER_LEN`, `TX_TLSHDR_LEN`), deferred-SKB infrastructure, request-socket helpers, and WR queue helpers (`enqueue_wr`, `dequeue_wr`).
- Dependencies: Linux socket/request_sock definitions and the `chtls.h` skb control-block types.
- Integration role: provides the constants used by `chtls_cm.c`, `chtls_hw.c`, and `chtls_io.c` when constructing CPLs and manipulating offloaded socket queues.
- Risks: helper macros directly reinterpret `skb->cb`; any layout drift breaks multiple subsystems at once. `chtls_reqsk_free()` assumes the request-socket slab and listener references were set up exactly as expected.
- Study notes: this header is mostly “mechanics glue”; the most useful parts to trace are the WR queue helpers and the meaning of `ULPCB_FLAG_*`.
