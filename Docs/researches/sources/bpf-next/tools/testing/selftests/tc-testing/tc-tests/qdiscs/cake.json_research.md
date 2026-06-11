# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake.json`
Purpose: option matrix for single-queue `cake` creation, replacement, change, deletion, and “no classes exposed” behavior. Important knobs include bandwidth, `autorate-ingress`, RTT, diffserv modes, flow isolation modes, `nat`, `wash`, GSO splitting, ACK filters, memory/overhead/MPU settings, `fwmark`, and `conservative ingress`; verification keys off the normalized `tc qdisc show` summary string. Dependencies: `nsPlugin` only, no traffic generation. Integration role: parser/echo regression suite for CAKE’s user-visible configuration encoding. Risks/study notes: these tests are tightly coupled to exact pretty-print ordering and defaults like `triple-isolate`, `split-gso`, and `rtt 100ms`; the class-show case intentionally asserts that CAKE does not expose class output.
