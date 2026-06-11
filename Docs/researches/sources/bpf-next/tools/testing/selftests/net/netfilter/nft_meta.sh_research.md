# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_meta.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_meta.sh`
- Purpose: selftest for nftables `meta` matches on loopback traffic inside one netns, validating `iif/iifname/iifgroup/iiftype`, `oif/*`, `nfproto`, `l4proto`, `mark`, `cpu`, and time-range matching.
- Important symbols/configuration: `ksft_skip=4`; one temporary namespace `ns0`; nft table `inet filter` with many named counters; `currentyear/lastyear` drive `meta time` rules; `check_one_counter()` and `check_lo_counters()` implement assertions.
- Dependencies: `nft`, `ip netns`, `ping`, `taskset`, loopback setup, and a kernel/userspace combo that supports named nft counters and `meta cpu/time`.
- Integration role: minimal functional coverage for metadata extraction and counter increments across input/output hooks; uses loopback ping so one request/reply yields expected `2` packets on most counters.
- Risks/study notes: packet-count assumptions are tight; `meta cpu 0` depends on `taskset -p 01 $$`; `mark 42` depends on `ping -m 42`; failure output is counter-centric, so this is a good reference for how selftests probe nft state without parsing full rulesets.
