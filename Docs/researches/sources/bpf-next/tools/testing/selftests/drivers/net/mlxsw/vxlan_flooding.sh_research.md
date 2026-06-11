# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_flooding.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_flooding.sh`
- Purpose: validates VXLAN flooding behavior when remote VTEPs are stored in a linked-list-like flood table, especially after deleting middle/head/tail records.
- Important symbols/config: 4-interface topology (`h1`, `swp1`, `rp1`, `rp2`), 12 remote VTEPs, packet counters tracked via tc ingress filters on `rp2`.
- Integration role: sends broadcast traffic with `$MZ`, counts encapsulated UDP packets per remote destination, and checks that flood replication tracks FDB zero-MAC entries after deletions.
- Dependencies: `tc_common.sh`, `lib.sh`, `tc`, `bridge`, `ip`, `$MZ`; also relies on VRF helpers and forwarding enable/restore.
- Risks: assumes deterministic per-destination packet counters and no background packets; filter ordering and cleanup are critical; comments encode expected hardware storage granularity.
- Study notes: useful for understanding how flood-list compaction bugs would surface in observable replication counts.
