# Research: sources/bpf-next/drivers/staging/most/net/net.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/most/net/net.c`
- Purpose: MOST core networking component that exposes one `struct net_device` per MOST interface, translating Ethernet frames to/from MOST MEP or MAMAC packet formats and wiring them into `most_component` callbacks.
- Key symbols: `skb_to_mamac()`, `skb_to_mep()`, `pms_is_mamac()`, `most_nd_open()/stop()/start_xmit()`, `comp_probe_channel()/comp_disconnect_channel()/comp_rx_data()`, `on_netinfo()`. `struct net_dev_context` tracks iface, netdev, RX/TX channels, and whether the link uses MAMAC framing.
- Dependencies/integration: uses Linux net core (`net_device`, `sk_buff`, `eth_type_trans`, carrier/dormant state) plus MOST core APIs (`most_start_channel`, `most_get_mbo`, `most_submit_mbo`, configfs/component registration). Registration is split across channel probes: one probe allocates the netdev, the second triggers `register_netdev()`.
- Risks: concurrency is subtle (`probe_disc_mt` plus `list_lock` plus `dev_hold/dev_put`); channel lifecycle assumes both directions exist before netdev use; `comp_rx_data()` reconstructs Ethernet headers differently for MAMAC vs MEP and drops unexpected framing with `-EIO`; comment notes disconnect ordering depends on `ndo_stop()` doing the actual channel shutdown.
- Study notes: MTU is auto-switched in `most_nd_set_mac_address()` based on a “zero-prefix MAC means MAMAC” heuristic; `on_netinfo()` may populate a previously invalid MAC from hardware and toggle carrier/dormant state.
