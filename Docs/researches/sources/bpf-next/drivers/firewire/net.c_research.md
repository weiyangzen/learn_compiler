# Research: sources/bpf-next/drivers/firewire/net.c

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/net.c`
- Purpose: implements IP over IEEE 1394 (`RFC 2734` for IPv4 and `RFC 3146` for IPv6), exposing a Linux `net_device` on top of FireWire unicast FIFO writes and broadcast GASP traffic.
- Important symbols/config: `struct fwnet_device` holds card-wide state, FIFO handler, broadcast ISO receive state, and peer list; `struct fwnet_peer` tracks node/generation/speed/payload limits; `struct fwnet_partial_datagram` plus `fwnet_frag_*`/`fwnet_pd_*` implement RFC fragment reassembly; queue sizing is controlled by `FWNET_MAX_QUEUED_DATAGRAMS`, `FWNET_MAX_FRAGMENTS`, and `FWNET_TX_QUEUE_LEN`.
- Dependencies: Linux networking (`net_device`, `header_ops`, `ethtool_ops`, SKBs), FireWire core request/ISO APIs (`fw_send_request`, `fw_iso_context_*`, `fw_core_add_address_handler`), and FireWire bus matching through `struct fw_driver`.
- Integration role: `fwnet_probe()` creates or reuses one `net_device` per `fw_card`, registers descriptors advertising RFC2734/RFC3146 capability, tracks peers as FireWire units appear/disappear, and maps FireWire addressing/broadcast semantics into Ethernet-like network delivery.
- Risks/study notes: the fragmentation/reassembly path is subtle and lock-heavy; `fwnet_frag_new()` uses `list_entry()` on `next`/`prev` neighbors in ways that merit close review around list-head boundaries; `fwnet_tx()` returns `NETDEV_TX_OK` even on internal send failures and only bumps error stats; the file itself notes unresolved cleanup gaps for partially sent/received fragmented datagrams during topology changes.
