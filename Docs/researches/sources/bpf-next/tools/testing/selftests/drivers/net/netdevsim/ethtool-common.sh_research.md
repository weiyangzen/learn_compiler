# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-common.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-common.sh`
- Purpose: shared helper for netdevsim ethtool tests.
- Important symbols/config: random `NSIM_ID`, sysfs/debugfs paths, pass/error counters, `make_netdev()` to create a netdevsim instance, `check()` assertion helper.
- Integration role: centralizes device lifecycle and result counting for the standalone shell tests.
- Dependencies: `modprobe`, `udevadm`, `/sys/bus/netdevsim`.
- Risks: `make_netdev()` ignores its `old_netdevs` snapshot and simply lists the created device’s `net/` directory, so caller must ensure one new interface per device context.
- Study notes: nearly every netdevsim ethtool script depends on its cleanup trap and `check()` semantics.
