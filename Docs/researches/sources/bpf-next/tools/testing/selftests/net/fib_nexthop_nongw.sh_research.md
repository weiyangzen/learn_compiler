# Research: sources/bpf-next/tools/testing/selftests/net/fib_nexthop_nongw.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib_nexthop_nongw.sh`
- Purpose: minimal regression test for a nexthop object that specifies only an egress device, not a gateway.
- Important symbols/configuration: `setup()` creates two namespaces, a dummy `eth0` with source address in `h1`, a veth pair to `h2`, then installs `nexthop id 1 dev veth0` and a route using `nhid 1`; main validates `route get` and `ping`.
- Dependencies/integration: depends on `lib.sh`, namespace support, and kernel nexthop-object routing.
- Risks/study notes: the test scope is intentionally narrow; it checks that route lookup and actual forwarding both work, but does not inspect source-address choice beyond “ping succeeds.”
