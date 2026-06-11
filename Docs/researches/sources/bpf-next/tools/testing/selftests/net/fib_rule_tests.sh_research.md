# Research: sources/bpf-next/tools/testing/selftests/net/fib_rule_tests.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib_rule_tests.sh`
- Purpose: validates IPv4/IPv6 FIB rule matching semantics and `route get` behavior, including VRF-aware matches and socket connect-path selection.
- Important symbols/configuration: routing tables `RTABLE`, `RTABLE_PEER`, `RTABLE_VRF`; device/address constants `DEV`, `DEV_ADDR*`, `GW_IP*`, `SRC_IP*`; generic helpers `fib_rule{4,6}_test_match_n_redirect()`, reject helpers, peer/VRF setup, and `fib_check_iproute_support()` feature gates.
- Dependencies: `lib.sh`; `ip` with modern `rule`/`route get` match keywords; generated `nettest`; `jq` is not used here; root and netns support required.
- Integration role: checks rule selectors across output and input lookups: `oif`, `iif`, `from`, `tos`/`dsfield`, `fwmark`, `uidrange`, `sport`/`dport`, masked port matches, `ipproto`, `dscp`, `flowlabel`, and VRF interface matching.
- Risks: relies on `ip rule help` / `ip route get help` output for capability detection and on `grep "table $RTABLE"` output parsing. Tests assume exact behavior of `route get` selectors and may vary with iproute2/kernel skew.
- Study notes: the connect tests are useful because they validate not just administrative lookup but actual socket option propagation (`IP_TOS` / `IPV6_TCLASS`) through TCP and UDP connect paths.
