# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/udp_tunnel_nic.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/udp_tunnel_nic.sh`
- Purpose: exhaustive netdevsim UDP tunnel NIC offload test covering VXLAN/GENEVE registration tables, overflow, replacement/vacancy, feature toggles, reset notifications, shared tables, static IANA entries, and injected errors.
- Important symbols/config: debugfs table files `udp_ports/table0/1`, many feature knobs (`udp_ports_open_only`, `udp_ports_sync_all`, `udp_ports_ipv4_only`, `udp_ports_shared`, resets, injected errors), encoded entries via `mke(port,type)`.
- Integration role: creates tunnel devices, observes hardware registration tables directly in debugfs and optionally via `ethtool --show-tunnels`, and checks synchronization under many lifecycle events.
- Dependencies: `ip`, `ethtool`, `netdevsim`, VXLAN/GENEVE/udp_tunnel modules, debugfs.
- Risks: by far the most stateful shell script here; uses retries for async workqueue convergence; broad coverage means failures can come from modules, feature flags, or cleanup drift.
- Study notes: the key abstraction is the two hardware tables: table0 for VXLAN-family, table1 for GENEVE/VXLAN-GPE sharing, with overflow semantics explicitly tested.
