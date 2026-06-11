# Research: sources/bpf-next/tools/testing/selftests/net/unicast_extensions.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/unicast_extensions.sh`
- Purpose: selftests for Linux handling of unconventional IPv4 unicast ranges, including reserved ranges and addresses expected to remain invalid.
- Important symbols/config: `_do_segmenttest`, `_do_route_test`, `segmenttest`, `route_test`; `expect_failure` flips expected outcomes for forbidden cases.
- Dependencies/integration: `lib.sh`, generated `nettest`, `ip`, `ping`, `timeout`.
- Risks/study notes: comments explicitly encode current kernel policy expectations; helper redirections suppress most output, so debugging failing cases requires re-running with manual visibility.
