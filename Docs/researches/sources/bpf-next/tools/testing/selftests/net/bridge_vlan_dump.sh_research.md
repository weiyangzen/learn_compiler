# Research: sources/bpf-next/tools/testing/selftests/net/bridge_vlan_dump.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bridge_vlan_dump.sh`
Tests bridge VLAN range grouping logic in detailed dumps. By creating adjacent VLANs and changing per-VLAN state such as `neigh_suppress`, `mcast_max_groups`, observed multicast group count, and inherited `mcast_enabled`, it asserts whether `bridge -d vlan show` should collapse entries into `10-11` or keep them separate. Dependencies are bridge VLAN global/port configuration, MDB operations, and `lib.sh`. Study note: this is effectively a dump-format correctness test tied to underlying per-VLAN option equality.
