# Research: sources/bpf-next/tools/testing/selftests/net/fib_nexthop_multiprefix.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib_nexthop_multiprefix.sh`
- Purpose: regression test for cached route exceptions in shared `fib_nh` / `fib6_nh` nexthops used by multiple prefixes, especially PMTU exceptions per remote host.
- Important symbols/configuration: topology `h0-r1-h1/h2/h3`; `setup()` creates namespaces, addresses, and shared nexthop IDs `4` and `6`; `change_mtu()` manipulates path MTU; `validate_v4_exception()` and `validate_v6_exception()` probe `route get` output for cached MTU.
- Dependencies/integration: depends on `lib.sh`, `taskset`, ping/ping6, namespace routing, and kernel route-cache exception reporting.
- Risks/study notes: the test is output-format-sensitive (`ip route get` greps for `cache .* mtu`); it pre-populates cached routes per CPU, so CPU topology and scheduler behavior matter; this is specifically about exception isolation across multiple destinations sharing one nexthop object.
