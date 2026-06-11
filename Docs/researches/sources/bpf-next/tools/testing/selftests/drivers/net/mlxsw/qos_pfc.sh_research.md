# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_pfc.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_pfc.sh`
- Purpose: validates PFC/lossless buffering by injecting a 10 MB priority-1 burst through overflow and PFC pools, then checking lossless delivery across a shaped bottleneck.
- Key symbols/config: `_500KB`, `_1MB`, `_10MB`; `switch_create` programs devlink pool sizes/types, port pool thresholds, TC-to-pool bindings, ETS qdiscs, `dcb buffer`, `dcb pfc`, per-port VLAN QoS maps, and a 200 Mbps shaper on `$swp2`; `test_qos_pfc` compares ingress/egress octets on prio 1.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; guarded by `bail_on_lldpad`. Logic depends on `ethtool` lane count to size PG1 headroom and assumes device semantics for static/dynamic pools and PFC pause propagation.
