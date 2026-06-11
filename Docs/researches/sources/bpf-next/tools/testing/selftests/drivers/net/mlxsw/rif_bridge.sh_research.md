# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_bridge.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_bridge.sh`
- Purpose: checks router-interface resource accounting when a bridge RIF is created, removed, or shifted as LAG/port master relationships change.
- Key symbols/config: `bridge_rif_add`, `bridge_rif_nomaster`, `bridge_rif_remaster`, `bridge_rif_nomaster_addr`, `bridge_rif_nomaster_port`, `bridge_rif_remaster_port`; setup builds `lag1`, `lag2`, and VLAN-aware `br1`, then uses `devlink_resource_occ_get rifs` deltas as the oracle.
- Dependencies / study notes / risks: depends on `teamd` (`REQUIRE_TEAMD=yes`), `lib.sh`, `devlink_lib.sh`, and helper `__addr_add_del`. Assertions rely on sleeps after topology changes, so test stability is tied to async RIF creation/destruction timing.
