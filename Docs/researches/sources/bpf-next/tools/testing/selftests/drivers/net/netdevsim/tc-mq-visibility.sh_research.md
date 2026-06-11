# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/tc-mq-visibility.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/tc-mq-visibility.sh`
- Purpose: validates visibility/count of child qdiscs under `mq` and `mqprio` roots as queue counts change.
- Important symbols/config: helper `n_children()` counts qdisc lines minus root; tests queue reconfiguration both before and after interface up, plus grafted real child qdiscs.
- Integration role: ensures qdisc topology tracks dynamic queue-count changes from `ethtool -L`.
- Dependencies: `ethtool-common.sh`, `tc`, `ethtool`.
- Risks: counting output lines from `tc qdisc show` is formatting-sensitive; one test depends on replacement of default child qdiscs.
- Study notes: focused on tc/userspace visibility, not packet behavior.
