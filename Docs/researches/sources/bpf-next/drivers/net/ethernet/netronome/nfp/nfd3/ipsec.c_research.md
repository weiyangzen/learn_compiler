# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/ipsec.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/ipsec.c`
- Purpose: small helper that sets NFD3 TX checksum flags correctly for IPsec offloaded skbs.
- Important symbols/config:
  - `nfp_nfd3_ipsec_tx()` inspects `xfrm_state`, `xfrm_offload`, outer IP version, and transport vs tunnel mode to select `NFD3_DESC_TX_*_CSUM` flags.
- Dependencies: Linux XFRM/IPsec metadata and `struct nfp_nfd3_tx_desc` from `nfd3.h`.
- Integration role: called from `dp.c:nfp_nfd3_tx()` instead of generic checksum setup when IPsec offload is active.
- Risks:
  - Only UDP/TCP inner/transport protocols are handled; other L4 protocols silently result in no checksum flag setup.
  - No encapsulation flag handling here; correctness depends on the firmware’s IPsec metadata semantics and `nfp_nfd3_prep_tx_meta()`.
- Study notes: this file is intentionally narrow; read it together with the `CONFIG_NFP_NET_IPSEC` branches in `dp.c` and `nfd3.h`.
