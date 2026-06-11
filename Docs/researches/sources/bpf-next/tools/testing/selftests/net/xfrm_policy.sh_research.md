# Research: sources/bpf-next/tools/testing/selftests/net/xfrm_policy.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/xfrm_policy.sh`
- Purpose: deep regression test for XFRM policy lookup, overlap/merge behavior, exceptions, threshold moves, and random insertion order.
- Important symbols/config: `do_esp`, `do_overlap`, `do_exception`, `check_xfrm`, `check_exceptions`, `check_hthresh_repeat`, `check_random_order`.
- Dependencies/integration: `lib.sh`, `ip xfrm`, `iptables` policy match counters, multiple namespaces forming an IPsec tunnel path.
- Risks/study notes: randomized policy insertion and random sleeps make runs less deterministic; counter-based tunnel-use detection is clever but indirect.
