# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_2d1c.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_topo_2d1c.sh`
Shared topology library for one server bond with two slaves, one bridge gateway, and one client. Important exports are namespace/IP/MAC globals, lifecycle helpers (`gateway_create`, `server_create`, `client_create`, `setup_prepare`, `cleanup`), `bond_reset()`, and `bond_check_connection()`; integration role is foundation for many bonding tests. Risk/study note: slave count is inferred by grepping `^eth`, so extra interfaces in the namespace change behavior.
