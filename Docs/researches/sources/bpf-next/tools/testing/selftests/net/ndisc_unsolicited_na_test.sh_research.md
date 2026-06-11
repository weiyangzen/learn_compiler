# Research: sources/bpf-next/tools/testing/selftests/net/ndisc_unsolicited_na_test.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ndisc_unsolicited_na_test.sh`
Purpose: validates IPv6 unsolicited Neighbor Advertisement behavior for the `accept_untracked_na` feature under combinations of `drop_unsolicited_na`, `accept_untracked_na`, and forwarding. Important flow is `setup()` of host/router namespaces, `link_up()` to trigger unsolicited NAs, `verify_ndisc()` checking for a `nud stale` neighbor entry, and `log_test()` result accounting. Dependencies: shared `lib.sh`, `ip`, `sysctl`, `tcpdump`, root privileges. Risks/study notes: `start_tcpdump()` starts capture but the script never waits on its result, so the real assertion is neighbor table state rather than packet capture completion.
