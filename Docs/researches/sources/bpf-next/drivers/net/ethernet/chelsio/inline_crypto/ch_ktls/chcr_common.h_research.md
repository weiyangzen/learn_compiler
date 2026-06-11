# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_common.h

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_common.h`
Small common helper header for Chelsio kTLS crypto work-request construction.

- Defines CHCR/TLS constants for salt size, key sizes, cipher/auth modes, CPL secure-PDU length, and protocol version selectors.
- `ktls_key_ctx` is the local key-context layout: header, salt, IV/auth field, and key/tag storage sized for AES-GCM.
- `FILL_KEY_CTX_HDR()` constructs the packed key-context header with validity, salt-present, and cipher/mac sizes.
- Inline helpers `chcr_copy_to_txd()`, `chcr_txq_avail()`, `chcr_txq_advance()`, `chcr_eth_txq_stop()`, `chcr_sgl_len()`, and `chcr_flits_to_desc()` encapsulate TX ring manipulation patterns.
- Depends on `cxgb4.h` for queue types and `SGE_MAX_WR_LEN`; the helpers assume the same ring/status-page layout used by the Chelsio Ethernet TX path.
- Integration role: abstracts a subset of queue arithmetic and copy/wrap logic for TLS offload code, paralleling patterns seen in `sge.c` and `chcr_ipsec.c`.
- Risks: wraparound copy logic in `chcr_copy_to_txd()` is subtle, and these helpers duplicate queue semantics found elsewhere, so divergence is a maintenance hazard.
- Study notes: this is a good compact reference for the descriptor-ring conventions used by the inline crypto transmit path.
