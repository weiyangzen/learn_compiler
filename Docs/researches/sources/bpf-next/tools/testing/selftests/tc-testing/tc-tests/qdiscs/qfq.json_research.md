# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/qfq.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/qfq.json`
Purpose: tests `qfq` qdisc plus class operations and several boundary conditions around class `weight`, `maxpkt`, MTU, and STAB overhead handling. Important setup patterns add the root qdisc first and then attach `class qfq` entries; the final Scapy-based test checks packet drops when computed packet size exceeds effective limits. Integration role: covers both configuration-plane and limited data-path behavior, including hardware/environment sensitivity through MTU manipulation and mirroring from `$DEV1` to `$DUMMY`. Risks/study notes: there are likely-output assumptions around class formatting and refcnts; the big-MTU/small-MTU tests rely on `ip link set` succeeding or being ignored with `|| /bin/true`, so failures may be masked into downstream expectations.
