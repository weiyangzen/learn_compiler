# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge.sh`
Purpose: selftest for L3 routing through a VLAN-aware bridge where the routed interface is the bridge device itself and one bridge port is repeatedly remastered / reconfigured.

Important symbols/configuration: `ALL_TESTS` exercises baseline IPv4/IPv6 reachability, `config_remaster`, removal/addition of bridge self PVID, and `config_late_pvid`; `router_create()` builds `br1` with `vlan_filtering 1`, assigns L3 addresses to `br1` and `$swp2`, and enslaves `$swp1`. `config_remove_pvid()` and `config_add_pvid()` mutate bridge self VLAN 1 state, while `config_late_pvid()` tests `vlan_default_pvid` timing relative to enslaving.

Dependencies: heavy use of `lib.sh` helpers such as `simple_if_init`, `__addr_add_del`, `vrf_prepare`, `forwarding_enable`, `ping_test`, `tests_run`; shell `ip` and `bridge` CLIs are the kernel control plane.

Integration role: validates that the bridge device can act as routed ingress while VLAN/PVID handling and bridge-port master changes do not break forwarding unexpectedly.

Risks/study notes: behavior depends on bridge self VLAN semantics and default PVID rules; the hardcoded `sleep 2` waits imply asynchronous kernel state propagation; failures around `config_remove_pvid` are intended and help isolate whether routing depends on the bridge self PVID.
