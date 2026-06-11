# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls.h

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls.h`
- Purpose: master shared header for the full `chtls` TLS TOE stack.
- Important symbols: it defines key-context bitfield macros, `struct chtls_dev` (adapter-global TLS TOE device), `struct chtls_sock` (per-socket offload state), `struct chtls_hws` (per-socket TLS hardware state), `struct tls_scmd`, and skb control-block layouts (`wr_skb_cb`, `blog_skb_cb`, `ulp_skb_cb`).
- Dependencies: heavy use of Linux crypto/TLS APIs plus Chelsio firmware/CPL headers and CHCR crypto support (`chcr_algo.h`, `chcr_core.h`, `chcr_crypto.h`).
- Integration role: all `.c` files in `chtls` share this ABI for connection state, key programming, WR chaining, TLS record metadata, and ULD dispatch.
- Risks: several TLS RX error macros appear typo-prone (`TLSRX_HDR_PKT_SPP_ERROR_V`, `TLSRX_HDR_PKT_MAC_ERROR_V/G` use inconsistent symbol names); skb `cb` overlays are extremely layout-sensitive; helpers like `csk_flag()` assume `sk_user_data` contains a valid inline-offload socket.
- Study notes: read `chtls_sock` together with `ulp_skb_cb`; most runtime behavior is encoded in flags, WR credit counters, and `tlshws` fields rather than in separate subsystems.
