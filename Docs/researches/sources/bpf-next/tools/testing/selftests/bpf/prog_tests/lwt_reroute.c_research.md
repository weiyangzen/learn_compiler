# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_reroute.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_reroute.c`
- Purpose: tests LWT rerouting (`lwt_xmit`) via skb marks and alternate routing-table lookup, including qdisc-drop regression coverage.
- Important symbols/config: `setup()` creates a tun target, adds a BPF xmit route on `TEST_CIDR`, and installs `ip rule`/table `100`; `overflow_fq()` uses `SO_TXTIME` to overflow `fq` and trigger qdisc drops.
- Dependencies/integration: uses `lwt_helpers.h`, raw object `test_lwt_reroute.bpf.o`, and thread-based namespace isolation like `lwt_redirect.c`.
- Risks/study notes: comments note only xmit hook is covered; the abnormal test is intentionally survival-oriented rather than behavior-precise.
