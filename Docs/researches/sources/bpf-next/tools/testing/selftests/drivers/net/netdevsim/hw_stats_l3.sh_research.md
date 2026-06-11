# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/hw_stats_l3.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/hw_stats_l3.sh`
- Purpose: tests device-requested/offload-requested hardware L3 stats exposure, failure rollback, counters, and monitoring across three netdevsim instances.
- Important symbols/config: three distinct simulated devices reloaded into `testns1`; debugfs `hwstats/<type>/enable_ifindex`, `disable_ifindex`, `fail_next_enable`.
- Integration role: cross-validates `ip -j stats show ... group offload` fields (`used`, `request`, packet counters) against netdevsim-side enablement.
- Dependencies: `lib.sh`, `ip`, `jq`, debugfs.
- Risks: multi-instance ordering assumption is explicit in rollback testing; sleeps are used to infer background counter increments.
- Study notes: this file is about two-party consent for hardware stats: the netdev and the driver both must opt in before `used=true`.
