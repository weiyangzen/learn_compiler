# Research: sources/bpf-next/drivers/net/netdevsim/udp_tunnels.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/udp_tunnels.c`
Implements programmable UDP tunnel NIC tables for netdevsim. It exposes set/unset/sync callbacks via `udp_tunnel_nic_info`, stores encoded `(port,type)` entries in debug-visible arrays, supports fault injection with `inject_error`, and can be configured for shared/open-only/IPv4-only/static-IANA behavior. Dependencies are UDP tunnel NIC APIs, debugfs, and shared per-device/per-port config fields from `netdevsim.h`. Risks/study notes: `nsim_udp_tunnels_info_create()` dynamically duplicates the static info table explicitly to test nonstandard ownership patterns; shared plus open-only is rejected up front.
