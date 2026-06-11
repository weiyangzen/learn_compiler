# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_lag.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_lag.sh`
Purpose: tests routing through a VLAN-aware bridge containing a team device, plus a routed team on the opposite side.

Important symbols/configuration: `lag2` is enslaved directly to bridge `br1` with `vlan_filtering 1`; `lag3` is a plain routed team. `ALL_TESTS` covers member churn on both teams, remastering `lag2`, and moving `lag3` into and back out of the bridge via `config_remaster_lag3()`.

Dependencies: `lib.sh`, teamd, `ip link`, and bridge support. `EXTRA_SOURCE` hook allows extra shell to be sourced after `lib.sh`.

Integration role: exercises interaction between bridge mastership and team mastership at the device level rather than VLAN-upper level.

Risks/study notes: moving `lag3` into `br1` is intentionally unusual and checks cleanup/state restoration logic; default `ALL_TESTS` is shell-parameterized, so callers can override test matrix.
