# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/mq.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/mq.json`
Purpose: tests `mq` root qdisc behavior on netdevsim-created multi-queue vs single-queue devices. Key configuration is direct sysfs provisioning via `/sys/bus/netdevsim/new_device`, then validation of per-queue child qdiscs and `class mq` dumps through regex counts of 4, 16, or 256. Integration role: exercises tc plus netdevsim dependency through `nsPlugin`, including negative cases like duplicate add, delete of nonexistent qdisc, invalid parent in replace, and single-queue rejection. Risks/study notes: heavy dependence on kernel queue numbering/output encoding and on serialized netdevsim use; the large-queue regexes are brittle and encode expected hexadecimal-like parent IDs.
