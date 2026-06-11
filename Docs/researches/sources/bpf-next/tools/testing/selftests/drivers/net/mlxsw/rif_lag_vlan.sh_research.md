# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag_vlan.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag_vlan.sh`
- Purpose: same resource-accounting theme as `rif_lag.sh`, but for VLAN uppers on a LAG, expecting two RIFs for `lag1.100` and `lag1.200`.
- Key symbols/config: creates `lag1.100` and `lag1.200` in `setup_prepare`; tests add/remove/remaster and the special case where a slave gets its own IP before leaving the LAG.
- Dependencies / study notes / risks: depends on `teamd`, `lib.sh`, and `devlink_lib.sh`. Occupancy math is explicit: add/remaster should change by `+2`, deslavement by `-2`, and deslavement-with-port-IP should net `-1`.
