# Research: sources/bpf-next/net/bridge/br_private_cfm.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private_cfm.h`
- Purpose: private declarations for bridge CFM support, including MEP creation/configuration, CCM config/TX control, and runtime status structures.
- Important symbols/config: `struct br_cfm_mep_create`, `struct br_cfm_mep_config`, `struct br_cfm_cc_config`, `struct br_cfm_cc_ccm_tx_info`, `struct br_cfm_mep_status`, `struct br_cfm_cc_peer_status`, `struct br_cfm_mep`, `struct br_cfm_peer_mep`, and the `br_cfm_*` API set.
- Dependencies/integration/risk notes: tied to `uapi/linux/cfm_bridge.h` and consumed indirectly by `br_netlink.c` via config/status fill/count helpers. The exposed structs show asynchronous lifetime and state propagation through `delayed_work`, RCU, and per-peer lists, so concurrency and ownership are the main study points.
