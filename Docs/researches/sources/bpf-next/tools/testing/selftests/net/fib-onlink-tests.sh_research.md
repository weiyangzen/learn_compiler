# Research: sources/bpf-next/tools/testing/selftests/net/fib-onlink-tests.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib-onlink-tests.sh`
- Purpose: validates `ip route ... onlink` acceptance and rejection rules for IPv4 and IPv6, including default table, VRF table, and multipath cases.
- Important symbols/configuration: associative arrays define interface names, addresses, test prefixes, connected/recursive gateways, and mapped addresses; `setup()` builds the namespace topology and VRF; `run_ip*()` helpers try route adds and compare return codes; `valid_onlink_*()` and `invalid_onlink_*()` encode the matrix.
- Dependencies/integration: depends on `lib.sh`, `ip` with VRF support, namespaces, and route/nexthop validation in the kernel.
- Risks/study notes: assertions are entirely command-return-code based; the array declaration `declare -A TEST_NET4IN6IN6` does not match later `TEST_NET4IN6[...]` use, which looks like a typo worth checking if behavior diverges.
