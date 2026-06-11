# Research: sources/bpf-next/tools/testing/selftests/net/broadcast_pmtu.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/broadcast_pmtu.sh`
Checks that a local broadcast route’s MTU is respected. The script creates a veth pair with client MTU 9000 and server MTU 1500, rewrites the client’s local broadcast route to `mtu 1500`, enables ICMP broadcast replies on the server, and sends an oversized broadcast ping with `-M want`. Dependencies are namespaces and route manipulation; the test is minimal but targets broadcast PMTU handling specifically.
