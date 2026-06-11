# Research: sources/bpf-next/tools/testing/selftests/net/route_hint.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/route_hint.sh`
- Purpose and role: shell regression test for the directed-broadcast route hint mechanism, using interface broadcast traffic and `lnstat` counters as the observable.
- Important symbols and dependencies: namespace/veth setup in `setup()`, GRO/NAPI tuning on the server side, `directed_bcast_hint_test()` measuring `.in_brd` before/after a `mausezahn` TCP broadcast blast, and tool checks for `mausezahn`, `jq`, `bc`.
- Risks and study notes: threshold-based assertion (`in_brd` delta must stay under 100) is indirect and somewhat performance-sensitive. Requires several niche user-space tools.
