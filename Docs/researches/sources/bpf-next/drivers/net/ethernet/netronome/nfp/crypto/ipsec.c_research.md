# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/ipsec.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/ipsec.c`
- Purpose: implements IPsec state offload programming, TX metadata preparation, and RX SA lookup/association.
- Important symbols/configuration:
  - Local enums encode firmware IPsec command/status, protocol, mode, cipher, cipher mode, hash type.
  - `struct nfp_ipsec_cfg_add_sa` and `struct nfp_ipsec_cfg_mssg` define the mailbox payload programmed into firmware.
  - `NFP_NET_IPSEC_MAX_SA_CNT` caps offloaded SA index space at 16K.
  - Public hooks: `nfp_net_ipsec_init/clean`, `nfp_net_ipsec_tx_prep`, `nfp_net_ipsec_rx`.
- Dependencies:
  - XFRM stack types/APIs (`xfrm_state`, `xfrmdev_ops`, `secpath_set`, `xfrm_offload`, `xa_*`).
  - NFP mailbox async-message path via `nfp_net_sched_mbox_amsg_work()` and `nfp_net_ipsec_cfg()`.
  - Device ID checks distinguish firmware capability on `PCI_DEVICE_ID_NFP3800`.
- Integration role:
  - Bridges kernel XFRM offload requests into device SA table programming.
  - Stores software-side SA index to `xfrm_state` mapping in `nn->xa_ipsec`, then uses metadata `meta->ipsec_saidx` on RX.
- Risks:
  - Many algorithm checks are device-specific and easy to regress when adding cipher support.
  - Endianness conversions for keys, SPI, IPv4/IPv6 addresses, and AEAD salt are explicit and critical.
  - RX path trusts `meta->ipsec_saidx - 1`; malformed metadata yields `-EINVAL`.
  - `x->xso.offload_handle = saidx + 1` reserves zero as invalid; all callers must preserve that convention.
- Study notes:
  - `nfp_net_xfrm_add_state()` is the main study target: it contains algorithm admission policy, key marshaling, SA allocation, and firmware submission.
  - `nfp_net_ipsec_cfg()` is a separate older mailbox path from CCM TLV mailbox used by TLS.
