# Research: sources/bpf-next/net/batman-adv/distributed-arp-table.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/distributed-arp-table.h`
- Purpose: DAT public API and inline helpers for assigning DHT addresses and accounting DAT packet subtypes.
- Important symbols: snoop hooks for outgoing/incoming ARP and DHCPACK traffic, `batadv_dat_drop_broadcast_packet`, `batadv_dat_init/free`, `batadv_dat_cache_dump`, `BATADV_DAT_ADDR_MAX`, `batadv_dat_init_orig_node_addr`, `batadv_dat_init_own_addr`, and `batadv_dat_inc_counter`.
- Dependencies/integration: feature-gated on `CONFIG_BATMAN_ADV_DAT`; consumers can call these hooks unconditionally and get inert stubs when DAT is disabled.
- Risks/study notes: disabled-mode stubs intentionally vary between `false`, `0`, and `-EOPNOTSUPP`; address assignment depends on `batadv_choose_orig()` from outside this subset.
