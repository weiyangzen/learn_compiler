# Research: sources/bpf-next/tools/testing/selftests/net/fcnal-test.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fcnal-test.sh`
- Purpose: large functional networking suite covering IPv4/IPv6 ping, TCP, UDP, address binding, runtime deletion, netfilter interactions, VRF behavior, and a few composed use cases.
- Important symbols/configuration: extensive global topology config (`NSA/NSB/NSC`, `VRF`, address plans, MD5 passwords); setup/teardown primitives `create_vrf()`, `create_ns()`, `connect_ns()`, `setup()`, `setup_lla_only()`, `cleanup()`; command wrappers `run_cmd*()` and reporting helpers `log_test*()`; dispatch groups `TESTS_IPV4`, `TESTS_IPV6`, `TESTS_OTHER`.
- Dependencies/integration: depends on `lib.sh`, a generated `nettest` binary, ping/ping6, iptables/ip6tables, VRF support, namespace support, sysctl knobs, and optional bridge/netfilter modules. The three wrapper scripts select subsets through `-t`.
- Risks/study notes: this is stateful and timing-heavy; many tests intentionally document odd kernel behavior rather than ideal behavior; there are many kernel-version-sensitive sysctls and comments noting cases that “should fail” but do not; this file is the central behavioral reference in the subset.
