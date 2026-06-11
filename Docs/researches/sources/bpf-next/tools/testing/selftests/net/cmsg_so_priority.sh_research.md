# Research: sources/bpf-next/tools/testing/selftests/net/cmsg_so_priority.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/cmsg_so_priority.sh`
- Purpose: validates `SO_PRIORITY` via both cmsg (`-Q`) and setsockopt (`-P`) by observing VLAN priority mapping on egress.
- Important symbols/configuration: `create_filter()` installs `tc flower` matches on `dummy1` egress using VLAN priority and destination IP; a VLAN subinterface with `egress-qos-map 0:0 ... 7:7` converts socket priority into observable VLAN PCP.
- Dependencies/integration: requires `jq`, `tc -j -s`, `ip netns`, and `./cmsg_sender`; packet delivery is checked by reading per-filter packet counters from JSON.
- Risks/study notes: assumes `tc` JSON schema and handle selection remain stable; raw traffic uses separate target IPs (`TGT*_RAW`) because the matching path differs; failures are counter-based rather than payload-based.
