# Research: sources/bpf-next/tools/testing/selftests/net/big_tcp.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/big_tcp.sh`
Namespace-based BIG TCP test for both IPv4 and IPv6. It sets large `gro/gso_*_max_size` values on a client-router-server topology, inserts TC conntrack actions on the router ingress, uses `iptables`/`ip6tables` raw-length counters to prove packets exceed 65535 bytes, and drives traffic with `netperf`. Dependencies are `netperf`, `ethtool`, `tc`, iproute2 support for `gso_ipv4_max_size`, and root privileges. Integration role is feature validation across GRO/GSO/TSO permutations, not just a socket-level test.
