# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_tx.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_tx.c`
Purpose: main transmit encapsulation path from Ethernet skb to one or more 802.11 fragments, with optional SNAP insertion, QoS classification, RTS frame insertion, and host-side encryption.
Important symbols/configuration: `libipw_xmit`, `libipw_alloc_txb`, `libipw_txb_free`, `libipw_copy_snap`, `libipw_encrypt_fragment`, `libipw_classify`; `struct libipw_txb` fragment array is the handoff unit to hardware drivers.
Dependencies: `libipw.h`, crypto callbacks, skb headroom/tailroom management, ethernet/IP header parsing, driver callbacks `hard_start_xmit` and `is_queue_full`.
Integration role: converts Linux L2 frames into chipset-driver-ready fragment bundles while respecting `fts`, `rts`, `iw_mode`, QoS, and security policy; hardware-specific drivers only need to map the prepared fragments into device TX descriptors.
Risks/study notes: heavy in-place skb mutation with manual length accounting; MSDU encryption and MPDU encryption can both participate depending on algorithm hooks; `NETDEV_TX_OK` is returned even after failed lower-level send cleanup, so caller semantics rely on internal stats rather than propagating errors; fragmentation math depends on `extra_*_prefix/postfix_len` from crypto backends.
