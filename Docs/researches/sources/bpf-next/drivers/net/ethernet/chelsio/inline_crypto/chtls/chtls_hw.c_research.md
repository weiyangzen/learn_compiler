# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_hw.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_hw.c`
- Purpose: hardware-facing TLS key programming and TCB field update logic.
- Important symbols: `chtls_set_tcb_field()` and `chtls_set_tcb_field_rpl_skb()` build `CPL_SET_TCB_FIELD`; `chtls_init_kmap()`, `get_new_keyid()`, and `free_tls_keyid()` manage NIC key-memory slots; `chtls_key_info()` builds the key context including GHASH-H; `chtls_setkey()` writes the key into ULP memory and programs TLS-related TCB state.
- Dependencies: AES key expansion/encryption, Chelsio ULP memory-write formats, CXGB4 send path, and `chtls_sock` key-state fields.
- Integration role: invoked from `setsockopt(SOL_TLS, TLS_TX/TLS_RX, ...)` to move TLS secrets into hardware and turn on RX/TX TLS processing.
- Risks: only AES-GCM-128/256 are supported; `chtls_key_info()` zeroes the copied key buffer inside `csk->tlshws.crypto_info`, so later code cannot assume the plaintext key remains there; if key WR succeeds but a later TCB update fails, the code frees the software keyid but may already have partially programmed hardware state.
- Study notes: RX enablement order matters: program key memory, set keyid, set TLS flags in TCB, reset sequence number, then clear RX quiesce.
