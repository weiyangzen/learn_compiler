# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d_lag.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d_lag.sh`
Purpose: extends the 802.1d bridge test to LACP teams on both host and switch sides, with VLAN uppers on top of LAG devices.

Important symbols/configuration: `REQUIRE_TEAMD="yes"` gates the test on teamd availability; `lag1`/`lag4` are host-side teams, `lag2`/`lag3` are switch-side teams; `br1` and `br2` enslave `lag2.100` and `lag2.200`. `ALL_TESTS` stresses both team-member deslave/enslave operations and remastering of `lag2` VLAN uppers.

Dependencies: `team_create`/`team_destroy`, VLAN helpers, VRF helpers from `lib.sh`; control plane is `ip link`, `ip route`, and teamd-backed LAG operation.

Integration role: validates stacked constructs: physical ports -> team -> VLAN upper -> bridge -> routed interface, plus mirrored topology on the far side.

Risks/study notes: many operations briefly bring members down/up, so race sensitivity is higher than in non-LAG tests; `config_wait()` explicitly waits on `lag2`/`lag3`, signaling convergence is part of the contract.
