# Research: sources/bpf-next/drivers/net/macsec.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/macsec.c`
- Purpose: full MACsec virtual netdevice implementation, including SecTAG formatting/parsing, AEAD encrypt/decrypt, replay protection, per-SA/SC/SecY state, generic netlink management, rtnl link ops, and optional hardware offload.
- Important symbols: `struct macsec_dev`, `macsec_eth_header`, `macsec_handle_frame()`, `macsec_encrypt()` / `macsec_decrypt()`, `macsec_post_decrypt()`, `macsec_update_offload()`, the `macsec_genl_ops[]` management commands, and `macsec_link_ops` for device creation/configuration.
- Dependencies/config: depends heavily on `net/macsec.h`, AEAD crypto (`gcm(aes)`), RCU/refcounted SA/SC lifetimes, GRO cells, metadata dst, generic netlink, rtnl, VLAN filter helpers, and optional MAC/PHY offload ops through `struct macsec_ops`.
- Integration role: owns both datapath and control plane for MACsec devices. RX interception is installed on the real device via `macsec_handle_frame`; userspace manages SecY/RXSC/SA/TXSA state through generic netlink and rtnl link attributes.
- Risks: this file is concurrency- and state-heavy: async crypto callbacks hold refs on skbs/devices/SAs, replay windows update under locks, and offload transitions are intentionally restricted when configured or running. Mismanaging RCU/refcounts or offload rollback would be dangerous.
- Study notes: break it into subsystems when reading: object lifetime helpers, TX path, RX path, SA/SC CRUD via genl, offload plumbing, and rtnl device lifecycle. `macsec_handle_frame()` is the central receive-state machine.
