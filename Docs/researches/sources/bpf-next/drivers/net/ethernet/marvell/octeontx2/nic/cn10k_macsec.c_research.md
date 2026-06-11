# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_macsec.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_macsec.c`
- Purpose: CN10K MACsec hardware offload implementation using AF mailbox-managed MCS resources.
- Important symbols: resource allocation/free helpers (`cn10k_mcs_alloc_rsrc`, `cn10k_mcs_free_rsrc`), TX/RX SecY/SC/SA programming (`cn10k_mcs_write_*`), software↔hardware object lookup helpers (`cn10k_mcs_get_txsc`, `cn10k_mcs_get_rxsc`), MACsec netdev ops table `cn10k_mcs_ops`, event handler `cn10k_handle_mcs_event()`, and init/free entry points.
- Dependencies: kernel MACsec APIs (`struct macsec_context`, `macsec_ops`, `macsec_pn_wrapped`), AES ECB helper usage for key hashing, and a large set of MCS mailbox message types from shared NIC headers.
- Integration role: PF-only optional feature behind `CONFIG_MACSEC`. It mirrors Linux MACsec objects into hardware resources: one TX flow/SecY/SC set per SecY plus RX SC/SA objects, then keeps hardware stats synchronized back into software counters.
- Risks: many higher-level configuration helpers chain several mailbox writes and ignore intermediate failures, so partial programming can occur. `cn10k_mcs_init()` logs an error on interrupt-config failure but still returns `0`, hiding initialization failure. Stats handling depends on snapshots and counter clears because some hardware counters are shared across policies.
- Study notes: TX flow matching is by source MAC, RX flow matching is by destination MAC + EtherType + SCI CAM. XPN wrap interrupt handling searches software lists to translate expired hardware SA IDs back to Linux MACsec SAs.
