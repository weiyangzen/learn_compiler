# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib_offload.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib_offload.sh`
- Purpose: validates visible IPv6 route offload indication (`offload` flag) for single-path and multipath routes, including replace/share/rate scenarios.
- Key symbols/config: `ipv6_offload_check()` is the central probe. Tests cover metric precedence, append/replace behavior, nexthop-group sharing, and large-scale route installation in `ipv6_route_rate()`.
- Dependencies/integration: uses `lib.sh` and `devlink_lib.sh`, but mostly interacts via `ip -6 route` and link-local topologies.
- Risks/study notes: `ipv6_route_rate()` appears to contain a visible typo (`nums_nhs` vs `num_nhs`) in its total calculation. Offload probing is grep-based and lightly synchronized (`sleep .1`), so races are part of the design envelope.
