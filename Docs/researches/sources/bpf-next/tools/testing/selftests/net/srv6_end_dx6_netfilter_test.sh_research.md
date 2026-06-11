# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_dx6_netfilter_test.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_dx6_netfilter_test.sh`
- Purpose: IPv6 counterpart of the DX4 netfilter test, validating `End.DX6` with lwtunnel netfilter hooks enabled.
- Important symbols/configuration: same pattern as DX4 but uses IPv6 host/core addresses, `ip6tables`, NDP proxying, and `seg6local action End.DX6 nh6 ...`.
- Dependencies/integration: requires root, `ip`, `ip6tables`, SRv6 DX6 support, and namespace-based IPv6 connectivity.
- Risks/study notes: comments still mention DX4 in places, so behavior should be read from commands rather than prose; like DX4, it asserts success through ping continuity after PREROUTING/rpfilter enablement.
