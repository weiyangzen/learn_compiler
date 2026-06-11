# Research: sources/bpf-next/tools/testing/selftests/tc-testing/scripts/taprio_wait_for_admin.sh

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/scripts/taprio_wait_for_admin.sh`
Purpose: polling helper that waits until a TAPRIO qdisc no longer reports an `"admin"` schedule in JSON output. Important symbols/config: loops on `$TC -j qdisc show dev $ETH root | jq '.[].options | has("admin")'` and sleeps one second between polls. Dependencies/integration: external helper for timing-sensitive TAPRIO tests; requires `jq`. Risks/study notes: infinite loop if the condition never clears, so caller-side timeouts matter.
