## `sources/bpf-next/tools/testing/selftests/net/fib_nexthops.sh`
- Purpose: large kselftest shell suite for Linux nexthop objects, nexthop groups, resilient groups, FDB nexthops, compat mode, mixed v4/v6 gateways, runtime forwarding, and long-running stress cases.
- Important symbols/configuration: `IPV4_TESTS`, `IPV6_TESTS`, `ALL_TESTS`; namespace topology built by `setup()` across `me`, `peer`, `remote`; helpers such as `check_nexthop*`, `check_route*`, `check_large_*`, `start_ip_monitor()`/`stop_ip_monitor()`, and sysctl toggles in `create_ns()`. `PING_TIMEOUT`, `VERBOSE`, `PAUSE*`, and `ksft_skip=4` drive runtime behavior.
- Dependencies: `lib.sh`; `ip`/`bridge` with `nexthop`, `fdb`, and `resilient` support; `jq` for JSON route parsing; `mausezahn` for refcount/torture tests; standard tools like `sed`, `awk`, `wc`, `timeout`, `dmesg`.
- Integration role: exercises user space and kernel ABI around `ip nexthop` and route installation, including notifications, device-down cleanup, mixed-family route validation, and bridge FDB attachment via `nhid`.
- Risks: highly environment-sensitive; many assertions compare exact `ip` output strings, so iproute2 formatting changes can break tests. Stress tests sleep for 300 seconds. Optional feature/tool gating is scattered per test. `run_cmd` uses `eval`, so quoting mistakes are brittle.
- Study notes: main structure is “create topology -> mutate nexthops/routes -> assert exact dump/get output or forwarding result”. The most kernel-specific coverage is in resilient bucket migration, FDB nexthop rules, compat-mode notification counts, and the refcount regression test in `ipv6_grp_refs()`.

## `sources/bpf-next/tools/testing/selftests/net/fib_rule_tests.sh`
- Purpose: validates IPv4/IPv6 FIB rule matching semantics and `route get` behavior, including VRF-aware matches and socket connect-path selection.
- Important symbols/configuration: routing tables `RTABLE`, `RTABLE_PEER`, `RTABLE_VRF`; device/address constants `DEV`, `DEV_ADDR*`, `GW_IP*`, `SRC_IP*`; generic helpers `fib_rule{4,6}_test_match_n_redirect()`, reject helpers, peer/VRF setup, and `fib_check_iproute_support()` feature gates.
- Dependencies: `lib.sh`; `ip` with modern `rule`/`route get` match keywords; generated `nettest`; `jq` is not used here; root and netns support required.
- Integration role: checks rule selectors across output and input lookups: `oif`, `iif`, `from`, `tos`/`dsfield`, `fwmark`, `uidrange`, `sport`/`dport`, masked port matches, `ipproto`, `dscp`, `flowlabel`, and VRF interface matching.
- Risks: relies on `ip rule help` / `ip route get help` output for capability detection and on `grep "table $RTABLE"` output parsing. Tests assume exact behavior of `route get` selectors and may vary with iproute2/kernel skew.
- Study notes: the connect tests are useful because they validate not just administrative lookup but actual socket option propagation (`IP_TOS` / `IPV6_TCLASS`) through TCP and UDP connect paths.

## `sources/bpf-next/tools/testing/selftests/net/fib_tests.sh`
- Purpose: broad FIB behavior regression suite covering route removal on device events, route add/append/replace semantics, metric handling, source-address cleanup, notifications, garbage collection, multicast/broadcast edge cases, policy-routing interactions, and multipath behavior.
- Important symbols/configuration: `TESTS` enumerates many sub-suites; `setup()` creates a basic dummy-backed namespace; `route_setup()` and `forwarding_setup()` build richer routed topologies; helpers `add_route*`, `check_route*`, `run_cmd`, `check_expected`, `link_stats_get`, and load-balance helpers organize repeated assertions.
- Dependencies: `lib.sh`; `ip` with `fibmatch`; optional tools per test include `ping6`, `ra6`, `rd6`, `socat`, `iptables`, `ip6tables`, `jq`, `bc`, `perf`, `mausezahn`, `ethtool`, `tc`.
- Integration role: exercises route ABI and kernel behavior from several angles: device unregister/down/carrier transitions, DSCP/dsfield lookup, IPv4-over-IPv6 gateways, VRF interactions, address metric propagation, GC of expiring IPv6 routes, RA-learned route promotion, and multipath lookup/load balancing.
- Risks: extremely broad and therefore brittle; many tests depend on optional tooling and kernel tracepoints. Output matching is string-based. Some cases depend on timers and sleeps. `fib4_nexthop()` is visibly unfinished (`<<< write me >>>`), so IPv4 nexthop coverage in `fib_nexthop_test()` is partial.
- Study notes: the script is split between “event reaction” tests near the top and “route semantic” tests later. The most ABI-relevant helpers are `add_route*`/`check_route*`, because they encode expected userspace-visible formatting after kernel merges, replacements, or metric changes.

## `sources/bpf-next/tools/testing/selftests/net/fin_ack_lat.c`
- Purpose: standalone latency probe for FIN/ACK race behavior using a loopback TCP client/server pair.
- Important symbols/configuration: `timediff()` converts `timeval` pairs to microseconds; `client()` loops forever creating short-lived TCP connections with `SO_LINGER {1,0}` and `TCP_NODELAY`, measures connect-send-read-close latency, and only prints when latency exceeds `100000` us; `server()` accepts, reads one integer, and closes immediately.
- Dependencies: libc networking APIs, `error()` from `<error.h>`, POSIX sockets/signals/fork.
- Integration role: binary used by the companion shell test to detect latency spikes by counting printed lines.
- Risks: signal handler likely calls `kill()` with reversed arguments (`kill(SIGTERM, child_pid)`), which makes cleanup semantics suspicious. `send()` result is unchecked. Server never writes back, so client’s `read()` is effectively waiting for EOF after close. Integer buffer is uninitialized before `send()`, though payload contents do not matter.
- Study notes: the latency threshold is intentionally coarse; normal iterations stay silent, and the shell harness treats any output line as a spike.

## `sources/bpf-next/tools/testing/selftests/net/fin_ack_lat.sh`
- Purpose: shell wrapper that runs `fin_ack_lat` for a fixed duration and fails if the binary prints any latency-spike lines.
- Important symbols/configuration: temporary log `tmpfile`; `cleanup()` kills `fin_ack_lat` by `pidof`; `do_test()` runs `./fin_ack_lat | tee $tmpfile`, sleeps for the requested runtime, then counts lines in the log.
- Dependencies: compiled `fin_ack_lat` binary in the current directory, `tee`, `mktemp`, `pidof`, `wc`, `awk`.
- Integration role: converts the C probe’s streaming output into a pass/fail selftest suitable for automated runs.
- Risks: `cleanup()` kills by process name, not saved PID, so concurrent instances could be affected. `set -e` means unexpected command failures abort the script. It assumes zero output means success and does not inspect child exit status.
- Study notes: the harness is intentionally minimal; semantics depend entirely on `fin_ack_lat.c` printing only anomalous events.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/Makefile`
- Purpose: registers forwarding selftests, support files, generated programs, and shared includes with the selftests build system.
- Important symbols/configuration: `TEST_PROGS` lists all forwarding shell tests; `TEST_FILES` lists helper libraries/config; `TEST_GEN_PROGS := ipmr`; `TEST_INCLUDES` pulls in shared shell library snippets; final inclusion is `../../lib.mk`.
- Dependencies: kernel selftests build framework via `lib.mk`; the generated `ipmr` binary; all listed shell scripts and helper files.
- Integration role: this is the manifest for the forwarding sub-suite. Adding/removing tests or helper scripts here controls install/build packaging and test discovery.
- Risks: purely declarative but easy to break through stale filenames or omission from `TEST_FILES`/`TEST_PROGS`. Ordering here matters for what gets shipped as test assets.
- Study notes: useful as the index for the forwarding subtree; the neighboring scripts depend on helpers such as `forwarding/lib.sh` being shipped through `TEST_FILES`.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_activity_notify.sh`
- Purpose: tests bridge FDB `activity_notify`, `inactive`, and `norefresh` behavior on static entries.
- Important symbols/configuration: `ALL_TESTS` has three focused cases; topology is a simple two-host bridge; `fdb_active_wait()` / `fdb_inactive_wait()` poll `bridge -d fdb get`; `LOW_AGEING_TIME` and wait helpers come from `lib.sh`.
- Dependencies: forwarding `lib.sh`; `bridge` with `activity_notify` support; `jq` for `updated` timestamp inspection; `mausezahn` via `$MZ`.
- Integration role: validates userspace-visible FDB state transitions and timestamp refresh semantics after data traffic or replace operations.
- Risks: timing-dependent due to bridge ageing and polling; exact debug output parsing may drift with iproute2 changes.
- Study notes: the interesting part is that the script distinguishes “inactive state bit”, “activity_notify enabled”, and “updated time reset” as separate kernel/user ABI surfaces.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_learning_limit.sh`
- Purpose: validates bridge learned-FDB accounting (`fdb_n_learned`) and enforcement of `fdb_max_learned`.
- Important symbols/configuration: `FDB_LIMIT=8`, `NUM_PKTS=16`, `FDB_TYPES` table classifies learned/static/user/extern_learn/local behavior; helpers `fdb_get_n_learned()`, `fdb_fill_learned()`, `fdb_add()` / `fdb_del()`, `check_accounting_*`, `check_limit_*`.
- Dependencies: forwarding `lib.sh`; `bridge`; `ip link` bridge attributes with `fdb_max_learned`; `jq`; packet generation through regular ping and host MAC rewriting.
- Integration role: checks both statistics and admission policy, including whether non-learned entry types count toward the learned limit or override learned state.
- Risks: learning relies on actual bridge forwarding side effects and short sleeps. MAC mutation of `$h1` is stateful and must be restored carefully. Capability detection depends on both iproute2 and kernel exposing bridge JSON fields.
- Study notes: this script is valuable for understanding the difference between “FDB entry exists” and “entry counts toward learned quota”; the `FDB_TYPES` table is the core model.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_local_vlan_0.sh`
- Purpose: tests `fdb_local_vlan_0` bridge behavior, especially MAC sharing between VLAN 0 and per-VLAN local FDB entries on 802.1d and 802.1q bridges.
- Important symbols/configuration: five test cases split by vlan_filtering and sharing toggle; helpers `adf_bridge_create()`, `check_fdb_local_vlan_0_support()`, `check_mac_presence()`, `do_end_to_end_test()`, `nonexistent_fdb_test()`, `misleading_fdb_test()`, and `change_mac()`.
- Dependencies: forwarding `lib.sh` and its `adf_*` helpers; `bridge`; `jq`; `tc` counters; `$MZ` traffic generator.
- Integration role: validates both control-plane FDB layout and data-plane forwarding when bridge or port MACs are shared through VLAN 0 lookups.
- Risks: heavily depends on helper-library behavior and TC counters. The tests intentionally mutate interface MACs and bridge options mid-run, so cleanup correctness matters.
- Study notes: the core distinction is whether local MACs appear duplicated per VLAN or shared via VLAN 0, and whether that sharing participates only in local-address fallback rather than arbitrary VLAN-aware lookup.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_igmp.sh`
- Purpose: extensive bridge IGMP snooping regression suite covering IGMPv2 joins/leaves, IGMPv3 include/exclude state machine transitions, timer-driven behavior, automatic `S,G` creation, and per-VLAN snooping with STP changes.
- Important symbols/configuration: `TEST_GROUP`, multicast MAC constants, and a set of prebuilt IGMPv3 payload hex strings (`MZPKT_*`); helper flows `v3include_prepare()`, `v3exclude_prepare()`, `v3cleanup()`, and many `brmcast_*` assertions supplied by `lib.sh`.
- Dependencies: forwarding `lib.sh`; `bridge`; `jq`; `$MZ`; multicast-aware helper functions from the shared library.
- Integration role: drives raw IGMP packets into a bridge and validates MDB/source-list/filter-mode state plus forwarding decisions observed from host ports.
- Risks: timing-sensitive because membership intervals and query timers are part of the tested semantics. Readability depends on understanding the encoded `MZPKT_*` payloads. Several tests reprogram bridge multicast timers and versions in-place.
- Study notes: the script is effectively a userspace model-validation harness for bridge multicast state transitions; the precomputed packet payloads are the key artifact to decode if studying exact IGMPv3 record types.

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_locked_port.sh`
- Purpose: validates locked bridge ports, static FDB authorization, and MAC Authentication Bypass (MAB) behavior.
- Important symbols/configuration: tests cover plain IPv4/IPv6 locking, VLAN locking, MAB enablement, roaming restrictions, config validation, flush semantics, and redirected traffic; key bridge controls are `locked`, `learning`, and `mab`.
- Dependencies: forwarding `lib.sh`; `bridge`; `$MZ`; `tc` for redirect testing.
- Integration role: exercises bridge port security features by checking that traffic is blocked until an authorized FDB entry exists, that MAB creates temporary locked entries, and that these entries behave correctly under roaming, disable, and redirect cases.
- Risks: correctness depends on implicit learning/FDB timing and on exact bridge FDB flags such as `locked`. Some tests toggle multiple port attributes at once, so failures can be hard to localize without verbose tracing.
- Study notes: the script’s central pattern is “generate traffic from a locked edge -> inspect FDB -> upgrade or clear authorization”. The `locked_port_mab_roam()` and `locked_port_mab_flush()` cases are the most informative for lifecycle semantics.
