# Research: sources/bpf-next/drivers/net/mhi_net.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/mhi_net.c`
- Purpose: raw-IP network driver over MHI channels, presenting MHI data pipes as `ARPHRD_RAWIP` netdevices with RX refill, TX queuing, stats, and fragmented RX reassembly.
- Important symbols: `struct mhi_net_dev` holds the MHI device, netdev, RX refill work, aggregate skb state, MRU, and per-CPU-safe stats; `mhi_ndo_xmit()` queues TX skbs to MHI and stops queue when descriptors fill; `mhi_net_dl_callback()` handles RX completion, including `-EOVERFLOW` fragment aggregation via `frag_list`; `mhi_net_rx_refill_work()` replenishes RX buffers from MTU or controller MRU; `mhi_net_newlink()` prepares MHI transfer channels and registers the netdev; ID table maps `IP_HW0` and `IP_SW0`.
- Dependencies: MHI core (`mhi_queue_skb`, `mhi_prepare_for_transfer`, `mhi_get_free_desc_count`, `mhi_queue_is_full`), netdevice core, skb APIs, u64 stats helpers.
- Integration role: converts a modem-oriented MHI transport into a Linux point-to-point raw IP interface. It relies on out-of-band control for carrier semantics and queue sizing from MHI descriptors.
- Risks: protocol detection uses first nibble only and falls back to `ETH_P_MAP`; RX aggregation assumes overflow fragments arrive in order and only clears `skbagg_head` on final success path; `mhi_net_newlink()` does not unprepare transfer if `register_netdev()` fails after successful `mhi_prepare_for_transfer()`.
- Study notes: the most nontrivial path is DL overflow handling, where multiple MHI buffers are stitched into one skb using `frag_list`. Also note queue wake/stop is tied directly to MHI descriptor pressure.
