# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/taprio.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/taprio.json`
Purpose: broad `taprio` coverage for add/delete/show, multiple schedule entries, txtime-delay, invalid interval/cycle-time constraints, child graft restrictions, and child `cbs` graft allowance. Important dependencies include netdevsim sysfs, `jq` for JSON verification in `dependsOn`, helper script `taprio_wait_for_admin.sh`, and detailed schedule syntax (`sched-entry`, `base-time`, `flags`, `clockid`). Integration role: this is a higher-complexity qdisc test set that probes both root scheduling configuration and parent/child qdisc topology rules. Risks/study notes: many cases are timing- and state-sensitive, especially admin schedule activation; regex and JSON checks assume specific `tc -j` schemas and qdisc debug output.
