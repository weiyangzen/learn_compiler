# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/nexthop.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/nexthop.sh`
- Purpose: large nexthop offload API test covering single nexthops, regular groups, resilient groups, resource exhaustion, replace/delete behavior, timers, bucket migration, and replay.
- Important symbols/config: namespace-local `IP`/`DEVLINK`, resource path `nexthops`, many debugfs injections under `fib/`.
- Integration role: uses `ip nexthop` objects as the public API and checks both textual object state and resource occupancy; resilient-group tests inspect bucket-to-NH assignments.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `ip nexthop`, `devlink`, `jq`, debugfs.
- Risks: very stateful and time-based, especially idle/unbalanced timer tests; many expectations assume precise occupancy accounting by netdevsim.
- Study notes: one of the richer behavioral specs in this subset; the resilient-group timer tests are especially valuable for understanding migration semantics.
