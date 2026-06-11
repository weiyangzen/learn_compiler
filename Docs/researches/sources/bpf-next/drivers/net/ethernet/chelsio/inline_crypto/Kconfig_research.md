# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Kconfig

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Kconfig`
Kconfig menu for Chelsio inline crypto features.

- Top-level gate is `CHELSIO_INLINE_CRYPTO`, default `y`, and dependent on `CHELSIO_T4`.
- Subfeatures are `CRYPTO_DEV_CHELSIO_TLS` (`chtls`), `CHELSIO_IPSEC_INLINE` (`ch_ipsec`), and `CHELSIO_TLS_DEVICE` (`ch_ktls`).
- TLS options depend on kernel TLS infrastructure (`TLS`, `TLS_TOE`, `TLS_DEVICE`); IPsec depends on XFRM offload and ESP offload symbols.
- `CHELSIO_TLS_DEVICE` additionally selects `CRYPTO_LIB_AES`, reflecting an explicit crypto-library dependency.
- Integration role: build-time feature gating for the `inline_crypto/` subtree.
- Risk: Kconfig dependencies are strict; missing `TLS_DEVICE` or `XFRM_OFFLOAD` prevents compilation regardless of source presence.
- Study notes: useful for understanding which modules are intended for offload-at-netdev level versus TOE/TLS-specific paths.
