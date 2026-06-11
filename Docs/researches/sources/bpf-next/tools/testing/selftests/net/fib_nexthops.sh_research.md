# Research: sources/bpf-next/tools/testing/selftests/net/fib_nexthops.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fib_nexthops.sh`
- Purpose: large kselftest shell suite for Linux nexthop objects, nexthop groups, resilient groups, FDB nexthops, compat mode, mixed v4/v6 gateways, runtime forwarding, and long-running stress cases.
- Important symbols/configuration: `IPV4_TESTS`, `IPV6_TESTS`, `ALL_TESTS`; namespace topology built by `setup()` across `me`, `peer`, `remote`; helpers such as `check_nexthop*`, `check_route*`, `check_large_*`, `start_ip_monitor()`/`stop_ip_monitor()`, and sysctl toggles in `create_ns()`. `PING_TIMEOUT`, `VERBOSE`, `PAUSE*`, and `ksft_skip=4` drive runtime behavior.
- Dependencies: `lib.sh`; `ip`/`bridge` with `nexthop`, `fdb`, and `resilient` support; `jq` for JSON route parsing; `mausezahn` for refcount/torture tests; standard tools like `sed`, `awk`, `wc`, `timeout`, `dmesg`.
- Integration role: exercises user space and kernel ABI around `ip nexthop` and route installation, including notifications, device-down cleanup, mixed-family route validation, and bridge FDB attachment via `nhid`.
- Risks: highly environment-sensitive; many assertions compare exact `ip` output strings, so iproute2 formatting changes can break tests. Stress tests sleep for 300 seconds. Optional feature/tool gating is scattered per test. `run_cmd` uses `eval`, so quoting mistakes are brittle.
- Study notes: main structure is “create topology -> mutate nexthops/routes -> assert exact dump/get output or forwarding result”. The most kernel-specific coverage is in resilient bucket migration, FDB nexthop rules, compat-mode notification counts, and the refcount regression test in `ipv6_grp_refs()`.
