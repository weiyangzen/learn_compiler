# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-features.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-features.sh`
- Purpose: checks that selected offload features are reported active and not fixed in ethtool JSON output.
- Important symbols/config: tests a short feature set (`tx-checksum-ip-generic`, `tx-scatter-gather`, `tx-tcp-segmentation`, `gso`, `gro`).
- Integration role: pure read-only validation of feature exposure.
- Dependencies: `ethtool-common.sh`, `ethtool --json`, `jq`.
- Risks: tied to exact JSON keys and feature names.
- Study notes: simplest netdevsim ethtool JSON test in the set.
