# Research: sources/bpf-next/drivers/net/vxlan/vxlan_mdb.c

Source group: `group-002716-7fd7e82cfeb8`
Grouped report: `Docs/researches/groups/group-002716-7fd7e82cfeb8_research.md`

## `sources/bpf-next/drivers/net/vxlan/vxlan_mdb.c`
- **Purpose:** Implements VXLAN multicast database support, including `(*,G)`, `(S,G)`, all-zero fallback entries, remote replication targets, source filters, netlink dump/get/add/delete, and multicast-aware transmit selection.
- **Important symbols/config:** `struct vxlan_mdb_entry_key` keys entries by source, group, and VNI; `struct vxlan_mdb_remote` binds an entry to a `vxlan_rdst` plus filter metadata; `vxlan_mdb_entry_skb_get()` resolves outgoing multicast traffic to an MDB entry; `vxlan_mdb_xmit()` clones/transmits to all allowed remotes; `VXLAN_F_MDB` in `vxlan->cfg.flags` indicates non-empty MDB state.
- **Dependencies:** Relies on rtnetlink bridge MDB message formats (`br_mdb_entry`, `MDBA_*` attrs), local transmit helper `vxlan_xmit_one()`, address helpers from `vxlan_private.h`, and kernel rhashtables/RCU list handling.
- **Integration role:** `vxlan_core.c` calls `vxlan_mdb_entry_skb_get()` before normal FDB lookup for multicast traffic, so this file overrides multicast replication behavior when MDB entries exist. It also plugs directly into `ndo_mdb_*` operations.
- **Risks:** Remote lookup matches only `remote_ip`, while replacement/deletion behavior later depends on full remote state in some paths; that makes semantic uniqueness worth double-checking. Source-list replace/delete logic synthesizes `(S,G)` forwarding entries and must keep them consistent with `(*,G)` mode changes. Only permanent MDB entries are supported; unsupported state/flag combinations are rejected early.
- **Study notes:** Track the config parser first (`vxlan_mdb_config_*`), then entry/remote creation/deletion, then `vxlan_mdb_entry_skb_get()` fallback order: exact `(S,G)`, then `(*,G)`, then all-zero group if not link-local multicast.
