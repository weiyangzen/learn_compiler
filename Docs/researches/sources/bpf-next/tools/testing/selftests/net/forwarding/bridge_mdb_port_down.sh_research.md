# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_port_down.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_mdb_port_down.sh`
Verifies that permanent MDB entries can be added and deleted while a bridge port is down, and still affect forwarding correctly after the port returns. Integration is simple (`mcast_querier 1`, `mcast_flood off`, `mcast_packet_test`), but the built-in `sleep 10` shows the test is explicitly compensating for bridge multicast grace-period timing.
