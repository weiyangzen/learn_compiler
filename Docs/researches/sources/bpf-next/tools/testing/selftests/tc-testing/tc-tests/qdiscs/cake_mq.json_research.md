# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake_mq.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake_mq.json`
Purpose: multi-queue CAKE coverage using `netdevsim`, validating that `cake_mq` installs a root plus one CAKE child per TX queue and rejects unsupported modes. Important symbols are `/sys/bus/netdevsim/new_device`, `$ETH`, repeated five-match regexes (`cake_mq` root + four child `cake 0: parent 1:[1-4]`), supported option propagation, and negative cases for `autorate-ingress`, sub-qdisc replacement, and single-queue devices. Dependencies: `nsPlugin`, writable sysfs for `netdevsim`, and device teardown via `del_device`. Integration role: verifies the special fan-out wrapper qdisc and its ABI with queue-counted devices. Risks/study notes: environment must support `netdevsim`; root-vs-child output count is central, so queue count changes or formatting differences will break many tests.
