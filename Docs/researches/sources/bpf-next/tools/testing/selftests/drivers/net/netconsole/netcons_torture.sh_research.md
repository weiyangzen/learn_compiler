# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_torture.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_torture.sh`
- Purpose: stress test for netconsole under concurrent target toggling, target creation/deletion, interface flaps, and repeated `/dev/kmsg` writes.
- Important symbols/config: `ITERATIONS` default 150; fixed `FORMAT=extended`, `IP_VERSION=ipv6`; background helpers `toggle_netcons_target`, `create_and_delete_random_target`, `toggle_iface`.
- Integration role: designed more for bug finding under sanitizers/lockdep/kmemleak than for precise functional assertions.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`.
- Risks: intentionally racy and nondeterministic; success mostly means “did not blow up”; background jobs and configfs contention are central.
- Study notes: this is a robustness workload, not a strict behavioral spec.
