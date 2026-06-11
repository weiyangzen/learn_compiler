# Research: sources/bpf-next/tools/testing/selftests/net/test_neigh.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_neigh.sh`
- Purpose: shell test for the `extern_valid` neighbor flag in both IPv4 ARP and IPv6 ND tables, including lifecycle and garbage-collection behavior.
- Important setup: two namespaces with a single veth pair, IPv4 and IPv6 addresses, and `keep_addr_on_down=1`; tests require `jq` and iproute2 support for `extern_valid`.
- Coverage: `extern_valid_common()` checks add/replace validation, incompatibility with invalid NUD state and initial `use`, persistence across `REACHABLE` and back to `STALE`, flush-on-admin-down but not carrier-loss, and survival across forced and periodic garbage collection while non-`extern_valid` stale peers are reclaimed.
- Dependencies/integration: relies on `lib.sh` harness helpers (`setup_ns`, `cleanup_all_ns`, `check_err`, `check_fail`, `log_test`), `ip ntable` JSON introspection, and dynamic tuning of global neighbor table thresholds.
- Risks/study notes: modifies global neighbor table GC thresholds and timers in the initial namespace, then restores them; because those are global kernel resources, concurrent tests could interfere. Timing is derived from `delay_probe`, `retrans`, `base_reachable`, and `gc_stale`, so slow systems can affect stability.
