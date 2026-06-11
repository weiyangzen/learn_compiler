# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ethtool.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ethtool.c`
- Implements most PF/VF ethtool surfaces: stats, channels, rings, IRQ coalescing, pause frames, RSS key/indir/hash fields, ntuple flows, FEC, link modes, timestamps, and separate VF op tables.
- Important symbols: `otx2_ethtool_ops`, `otx2vf_ethtool_ops`, RSS helpers (`otx2_get_rss_hash_opts()`, `otx2_set_rxfh()`), ring/channel setters, `otx2_get_fwdata()`, and FEC/link-mode translation helpers.
- Dependencies: ethtool core, CGX firmware mailbox replies, PTP helpers, flow APIs, RSS APIs, and queue-stat update helpers.
- Integration role: user-facing control plane for nearly every runtime NIC knob; it fans into flow management, queue reconfiguration, mailbox-based port settings, and PTP.
- Risks: several getters perform mailbox I/O and can be relatively expensive. `otx2_set_channels()` stops the interface first; if `otx2_set_real_num_queues()` fails, the function returns without reopening the device. RSS getters intentionally skip AF_XDP zero-copy queues, so returned indirection tables can be sparse/stale at those positions.
- Study notes: PF stats include CGX/RPM and FEC counters when supported; VF stats are trimmed. Link-mode translation is done manually from CGX firmware bitmaps to ethtool link-mode masks.
