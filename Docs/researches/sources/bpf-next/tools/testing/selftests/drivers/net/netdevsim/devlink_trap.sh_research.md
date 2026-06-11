# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_trap.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_trap.sh`
- Purpose: exercises devlink trap APIs against netdevsim, including trap/group actions, metadata, stats, policers, binding, and port/device deletion while packets are in flight.
- Important symbols/config: sources `devlink_lib.sh`; heavy use of debugfs fault injection (`fail_trap_drop_counter_get`, `fail_trap_group_set`, etc.); `DEVLINK_DEV=netdevsim/netdevsim1337`.
- Integration role: checks userspace-visible trap state/statistics and uses bring-up/down plus repeated device recreation to stress teardown paths.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `devlink`, `jq`, `udevadm`, debugfs.
- Risks: many tests assume exact trap taxonomy exposed by netdevsim; port/device delete tests intentionally never fail and serve mainly as crash/leak detection.
- Study notes: trap library helpers hide most JSON parsing; this script is a scenario catalog for devlink trap semantics.
