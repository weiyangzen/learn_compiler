# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.h

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.h`
- Purpose: private definitions for the Chelsio kTLS ULD.
- Important symbols: `struct chcr_ktls_info` is the per-offloaded-socket state carrier; `struct chcr_ktls_uld_ctx` is the per-adapter ULD context with `tid_list` xarray; constants such as `CHCR_KTLS_KEY_CTX_LEN`, `CHCR_KTLS_WR_SIZE`, and `FALLBACK` define descriptor sizing and fallback signaling.
- Dependencies: CXGB4 core headers (`cxgb4.h`, `t4_msg.h`, `t4_tcb.h`, `l2t.h`, `cxgb4_uld.h`, `clip_tbl.h`) and shared CHCR crypto definitions.
- Integration role: inline helpers `chcr_get_ktls_tx_info()`, `chcr_set_ktls_tx_info()`, and `chcr_get_first_rx_qid()` bridge Linux TLS per-socket driver storage with adapter-local ULD state.
- Risks: the TLS private state must fit inside `TLS_DRIVER_STATE_SIZE_TX`; all callers depend on the `tid == -1`/`atid == -1` sentinel convention; `FALLBACK` is a plain integer sentinel rather than an enum/error code.
