# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/rif_lag.sh`
- Purpose: verifies RIF occupancy behavior for plain LAG devices when IPs are added and when member ports leave/rejoin.
- Key symbols/config: `lag_rif_add`, `lag_rif_nomaster`, `lag_rif_remaster`, `lag_rif_nomaster_addr`; setup forms `lag1`/`lag2` from two switch ports and compares `devlink_resource_occ_get rifs` before and after mutations.
- Dependencies / study notes / risks: depends on `teamd`, `lib.sh`, `devlink_lib.sh`, and `__addr_add_del`. The address-on-slave case is checking that a slave IP stays dormant until deslavement, so it is a resource-accounting regression test rather than a datapath test.
