# Research: sources/bpf-next/net/tls/tls_device_fallback.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tls/tls_device_fallback.c`
Implements software re-encryption fallback for packets that cannot be transmitted through the intended TLS offload device, plus initialization of the fallback AEAD context. The main path is `tls_sw_fallback()`, which reconstructs the relevant TLS record fragments from offload metadata, re-encrypts them with `tls_enc_skb()`, adjusts checksums/header ownership, and returns a replacement skb.

Dependencies are TLS core helpers from `tls.h`, scatterwalk/AEAD crypto APIs, skb fragment accounting, and TX record lookup from the offload context. Risks/study areas are record reconstruction correctness under retransmit/partial overlap, careful skb ownership and `sk_wmem_alloc` adjustments in `complete_skb()`, and the assumption that the tracked record list and TCP sequence mapping stay aligned enough to reproduce ciphertext exactly when the offload path is bypassed.
