# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_nh.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_nh.sh`
Purpose: validates VXLAN FDB nexthop-group integration.

Important symbols/config:
- `basic_tx_common()` builds a `dummy1` egress path, creates `ip nexthop ... fdb` objects (`id 1`, group `id 10`), binds a static FDB entry on `vx0` with `nhid 10`, then checks both nexthop stats and egress `tc` stats.
- `learning()` and `proxy_common()` are crash/regression tests for learning refresh and ARP/ND proxy paths when the FDB target is a nexthop group.

Dependencies:
- `lib.sh` for `setup_ns`, `cleanup_all_ns`, `busywait`, `until_counter_is`, `check_err`, `log_test`, `tc_rule_handle_stats_get`, `require_command`.
- Tools: `mausezahn`, `arping`, `ndisc6`, `jq`.

Integration role:
- Confirms kernel paths that previously assumed ordinary remote destinations also behave with `nhid`-backed FDB entries.

Risks:
- `learning()` and proxy tests mainly assert “kernel does not crash”; they do not deeply validate datapath correctness.
- JSON field assumptions in `nh_stats_get()` tie the test to specific `iproute2` output structure.

Study notes:
- The core contract here is that VXLAN FDB entries may reference nexthop groups and still update stats / survive special control paths.
