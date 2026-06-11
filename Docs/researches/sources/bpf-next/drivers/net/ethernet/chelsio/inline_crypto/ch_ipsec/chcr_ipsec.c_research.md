# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.c

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.c`
Implements Chelsio T6 inline IPsec TX offload as a CXGB4 ULD and XFRM device offload provider.

- Registers a ULD via `ch_ipsec_uld_info` with state callbacks, TX handler, and `xfrmdev_ops`; module entry/exit call `cxgb4_register_uld()` / `cxgb4_unregister_uld()`.
- XFRM state admission is in `ch_ipsec_xfrm_add_state()`: only ESP AEAD, IPv4/IPv6, transport/tunnel mode, no encapsulation/compression/auth-only, `seqiv`, and crypto offload type are accepted.
- SA material is stored in `ipsec_sa_entry`; `ch_ipsec_setauthsize()` chooses HMAC truncation control bits, and `ch_ipsec_setkey()` extracts AES-GCM key/salt and computes GHASH subkey `H`.
- TX work request construction is layered through `calc_tx_sec_flits()`, `ch_ipsec_crypto_wreq()`, `copy_key_cpltx_pktxt()`, `copy_cpltx_pktxt()`, and optional `copy_esn_pktxt()` for ESN/AAD/IV handling.
- `ch_ipsec_xmit()` reuses cxgb4 TX helpers (`cxgb4_reclaim_completed_tx`, `cxgb4_map_skb`, `cxgb4_write_sgl`, `cxgb4_inline_tx_skb`, `cxgb4_ring_tx_db`) and writes into the standard Ethernet TX queue set.
- Dependencies span Linux XFRM/TLS-era crypto APIs, Chelsio ULD APIs, and the core cxgb4 SGE queue format; this is not standalone IPsec logic.
- Risks: state validation is strict but `ch_ipsec_setkey()` return is ignored by `ch_ipsec_xfrm_add_state()`, `sa_entry->hmac_ctrl` stores a possibly negative error, and only specific AES-GCM key/ICV sizes are supported.
- Study notes: this code only covers TX crypto offload plumbing; there is no inbound datapath here, and queue mechanics intentionally piggyback on existing cxgb4 TX infrastructure.
