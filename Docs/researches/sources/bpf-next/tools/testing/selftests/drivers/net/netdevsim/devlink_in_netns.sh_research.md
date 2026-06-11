# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_in_netns.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_in_netns.sh`
- Purpose: verifies a netdevsim devlink instance created inside a network namespace is visible there along with its ports/netdevs.
- Important symbols/config: creates `netdevsim10` with 4 ports in `testns1`, uses `devlink -N`.
- Integration role: asserts both `dev show` and per-port `netdev` names work correctly inside the namespace.
- Dependencies: `lib.sh`, `devlink`, `jq`, `ip netns`.
- Risks: setup writes `new_device` from inside `ip netns exec`; relies on namespace handling for bus control paths.
- Study notes: narrowly focused on namespace scoping rather than functional devlink operations.
