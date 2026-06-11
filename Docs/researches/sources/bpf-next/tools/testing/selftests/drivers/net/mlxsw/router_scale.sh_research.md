# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_scale.sh`
- Purpose: shared scale-test helper for route offload limits, generating large batches of host routes and waiting for `offload` flags to appear.
- Key symbols/config: `ROUTER_NUM_NETIFS`, `TIMEOUT`, `router_routes_create`, `wait_for_routes`, `router_test`; writes `route add 193.x.y.z/32 dev $rp2` lines to `ROUTE_FILE` and measures deltas by grepping `ip route` output for `offload` without `offload_failed`.
- Dependencies / study notes / risks: expects caller wrappers to provide `router_get_target`; depends on `busywait`, VRF helpers, and device offload annotations. Route generation is brute-force and cleanup only removes the temp file, so callers must rely on namespace/device teardown for state reset.
