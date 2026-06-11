# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/qdiscs.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/infra/qdiscs.json`
Purpose: heavy regression pack for qdisc/class interaction bugs, especially notification paths, backlog accounting, reentrant enqueue, active-list corruption, forbidden parent/child combinations, and use-after-free scenarios. Important structures include deep qdisc trees (`drr`/`hfsc`/`netem`/`blackhole`, `tbf` with many child AQMs, `ets` active-list cases), `matchJSON` validation for byte/packet/backlog counters, and mixed traffic generators (`ping`, `scapy`). Dependencies: mostly `nsPlugin`, sometimes `scapyPlugin`, plus real interface state, addresses, and classful parents. Integration role: this file is the kernel-regression bridge in the tc-testing corpus, targeting behavioral invariants rather than simple CLI parsing. Risks/study notes: many tests are timing-sensitive (`sleep`, short `ping` timeouts), stats-based, and depend on exact queueing side effects, so they are the most environment-fragile cases in this subset.
