# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/psample.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/psample.sh`
- Purpose: checks psample packet generation, group number changes, and optional metadata fields from netdevsim.
- Important symbols/config: debugfs under `psample/` controls `enable`, `group_num`, `in_ifindex`, `out_ifindex`, `out_tc`, occupancy, and latency knobs; captures `psample` userspace output to a temp file.
- Integration role: enables periodic sampled packets in the namespace and validates that userspace sees the configured metadata.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `psample` userspace tool, debugfs.
- Risks: capture relies on timeout and textual `psample` output format; metadata presence/absence is string-matched.
- Study notes: concise example of how netdevsim synthesizes sampled packets for control-plane validation.
