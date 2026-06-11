# Research: sources/bpf-next/drivers/net/dummy.c

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/dummy.c`
- Purpose: minimal pseudo-netdevice that accepts packets, timestamps them, accounts transmit stats, and discards payloads.
- Important symbols/config: `dummy_xmit()` increments per-CPU light stats with `dev_lstats_add()`, timestamps, and frees the skb; `dummy_setup()` configures Ethernet defaults but disables ARP/multicast, enables software GSO/checksum-style features, sets `IFF_NO_QUEUE`, random MAC, and fixed MTU 0. `numdummies` module parameter controls how many devices are created at init.
- Dependencies: netdevice core, rtnl link registration, ethtool timestamp info helpers, and per-CPU lightweight stats.
- Integration role: registers an RTNL link kind `"dummy"` and pre-creates `numdummies` devices during module init via `dummy_init_one()`. Also supports netlink-created devices through `dummy_link_ops`.
- Risks/study notes: transmit path is intentionally sink-only; there is no RX side. `set_multicast_list()` is a stub because multicast state is irrelevant. MTU is hard-clamped to 0, which is unusual but consistent with a non-transmitting placeholder device.
