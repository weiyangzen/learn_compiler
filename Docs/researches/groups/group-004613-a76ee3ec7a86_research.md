## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan.sh`
- Purpose: mlxsw-specific VXLAN selftest covering configuration sanitization and “offload” indication for FDB entries, local decap routes, and VLAN-aware bridge setups.
- Important symbols/config: env-tunable addresses (`LOCAL_IP_1/2`, `PREFIX_LEN`, `MC_IP`, `IP_FLAG`), `UDPCSUM_FLAFS` string passed into `ip link add`, `ALL_TESTS`, `TIMEOUT`; shared helpers come from `../../../net/forwarding/lib.sh`.
- Integration role: creates bridges, VXLAN devices, dummy devices, and bridge/FDB/VLAN state, then validates kernel/user visible offload markers via `bridge fdb show` and `ip route show table local`.
- Dependencies: `ip`, `bridge`, selftest lib functions like `check_err`, `check_fail`, `busywait`, `wait_for_offload`, `grep_bridge_fdb`, `log_test`.
- Risks: highly timing-sensitive; assumes offload indication semantics in `bridge`/`ip` output; cleanup correctness matters because many tests mutate shared names (`br0`, `vxlan0`, `vxlan1`); typoed variable name `UDPCSUM_FLAFS` is intentional locally but easy to misread.
- Study notes: the script models mlxsw constraints explicitly: single-VTEP shared properties, multicast/TTL/TOS/local-IP restrictions, and VLAN/VNI mapping rules.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto.sh`
- Purpose: verifies mlxsw veto paths for VXLAN FDB operations that cannot be offloaded, including create/replace/append/changelink rollback scenarios.
- Important symbols/config: `LOCAL_IP`, `REMOTE_IP_1/2`, `UDPCSUM_FLAFS`, `MC_IP`, `ALL_TESTS`; one bridge plus one VXLAN device is prepared once for all tests.
- Integration role: uses `bridge fdb` and `ip link set ... type vxlan` error paths and checks for driver extack text containing `mlxsw_spectrum`.
- Dependencies: `lib.sh`, `ip`, `bridge`, `grep`; requires stderr content from kernel/userspace plumbing to preserve extack strings.
- Risks: extack string match is driver-name specific; failures can come from userspace formatting changes rather than kernel behavior; setup uses fixed names (`br0`, `vxlan0`).
- Study notes: good minimal reference for how selftests distinguish “command failed” from “failed with the expected driver veto reason”.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto_ipv6.sh`
- Purpose: IPv6 wrapper for `vxlan_fdb_veto.sh`.
- Important symbols/config: overrides `LOCAL_IP`, `REMOTE_IP_1/2`, checksum flags (`udp6zerocsumrx udp6zerocsumtx`), and multicast group `FF02::2`, then sources the base script.
- Integration role: reuses identical test logic while changing only address-family-sensitive inputs.
- Dependencies: whatever `vxlan_fdb_veto.sh` requires.
- Risks: wrapper assumes the sourced script consumes only these globals for family differences.
- Study notes: pattern used repeatedly in this directory: family-specific wrappers export shell variables before sourcing the shared implementation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_flooding.sh`
- Purpose: validates VXLAN flooding behavior when remote VTEPs are stored in a linked-list-like flood table, especially after deleting middle/head/tail records.
- Important symbols/config: 4-interface topology (`h1`, `swp1`, `rp1`, `rp2`), 12 remote VTEPs, packet counters tracked via tc ingress filters on `rp2`.
- Integration role: sends broadcast traffic with `$MZ`, counts encapsulated UDP packets per remote destination, and checks that flood replication tracks FDB zero-MAC entries after deletions.
- Dependencies: `tc_common.sh`, `lib.sh`, `tc`, `bridge`, `ip`, `$MZ`; also relies on VRF helpers and forwarding enable/restore.
- Risks: assumes deterministic per-destination packet counters and no background packets; filter ordering and cleanup are critical; comments encode expected hardware storage granularity.
- Study notes: useful for understanding how flood-list compaction bugs would surface in observable replication counts.

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan_ipv6.sh`
- Purpose: IPv6 specialization of `vxlan.sh`, adding IPv6-only sanitization differences.
- Important symbols/config: `ADDR_FAMILY=ipv6`, IPv6 local addresses, `/128` prefix, IPv6 zero-checksum flags, `IP_FLAG=-6`; overrides two test functions before sourcing `vxlan.sh`.
- Integration role: reuses the large base VXLAN test matrix but substitutes IPv6-specific expectations: learning enabled should fail, and RX/TX zero-checksum requirements are checked independently.
- Dependencies: base `vxlan.sh`.
- Risks: function override ordering is crucial; if `vxlan.sh` later renamed those hooks, this wrapper would silently stop specializing behavior.
- Study notes: demonstrates shell-based polymorphism by defining family-specific function names consumed indirectly by the sourced script.

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_id.py`
- Purpose: Python harness that validates `SO_INCOMING_NAPI_ID` support through a helper server.
- Important symbols/config: `NetDrvEpEnv` provides endpoint addresses and remote namespace; `rand_port()`, `bkg()`, and `cmd()` orchestrate the helper and client traffic.
- Integration role: starts `napi_id_helper`, sends one TCP byte from the remote endpoint with `socat`, and expects helper exit code 0.
- Dependencies: `lib.py` test framework, `socat`, compiled `napi_id_helper` binary in `cfg.test_dir`.
- Risks: almost all validation is delegated to the helper; if helper startup races or `socat` is unavailable remotely, the test fails for infrastructure reasons.
- Study notes: very thin control plane; most kernel-facing logic is in the C helper.

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_id_helper.c`
- Purpose: helper server for `napi_id.py` that accepts one TCP connection and verifies `SO_INCOMING_NAPI_ID` returns a nonzero ID.
- Important symbols/config: `getaddrinfo(argv[1], argv[2])`, passive TCP socket, `getsockopt(... SO_INCOMING_NAPI_ID ...)`, `ksft_ready()` / `ksft_wait()` synchronization hooks.
- Integration role: provides the kernel-facing assertion that Python cannot easily express directly; exits nonzero on address, socket, bind/listen/accept, or getsockopt failure.
- Dependencies: libc socket APIs, `../../net/lib/ksft.h`.
- Risks: no explicit `argc` validation; some error paths leak `server`; `accept(server, NULL, 0)` is unusual but valid because addr args are unused.
- Study notes: the core assertion is simple: NAPI ID must exist and be nonzero for the accepted socket.

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_threaded.py`
- Purpose: tests persistence and restoration of threaded NAPI state across queue-count changes.
- Important symbols/config: direct sysfs writes to `/sys/class/net/<if>/threaded`, netlink family `NetdevFamily().napi_get/napi_set`, queue changes via `ethtool -L`.
- Integration role: verifies both device-level threaded defaults and per-NAPI overrides survive queue destruction/recreation.
- Dependencies: `lib.py`, `ethtool`, sysfs threaded knob, netlink NAPI API support.
- Risks: assumes at least two NAPI instances and combined queues >= 2; queue reconfiguration may be driver-limited; test depends on stable NAPI IDs surviving transitions.
- Study notes: `_setup_deferred_cleanup()` is the key fixture helper; the assertions distinguish persistent config (`threaded`) from runtime thread PID presence.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/Makefile`
- Purpose: registers netconsole shell selftests and shared include files with kselftest build logic.
- Important symbols/config: `TEST_INCLUDES` pulls `lib.sh` and `lib_netcons.sh`; `TEST_PROGS` enumerates seven shell tests; includes `../../../lib.mk`.
- Integration role: build/packaging manifest only; determines which scripts are installed/executed by kselftest.
- Risks: missing helper includes would break deployed tests; ordering only matters for readability.
- Study notes: no compilation targets here, just discovery metadata.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_basic.sh`
- Purpose: smoke test for dynamic netconsole target delivery across both basic/extended formats and IPv4/IPv6.
- Important symbols/config: loops over `FORMAT in {basic,extended}` and `IP_VERSION in {ipv6,ipv4}`, writes printk levels, uses `/tmp/${TARGET}` as receive file.
- Integration role: sets up namespace/interfaces through `lib_netcons.sh`, configures a target, optionally adds userdata, listens with `socat`, writes to `/dev/kmsg`, and validates received payload formatting.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`, `socat`, configfs/dynamic netconsole support.
- Risks: reuses a fixed output path; relies on busywait timing and kernel log routing; test explicitly pollutes `/dev/kmsg`.
- Study notes: this is the simplest end-to-end netconsole path and establishes the library workflow used by later tests.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_cmdline.sh`
- Purpose: tests netconsole module configuration via `modprobe netconsole "<cmdline>"` rather than dynamic configfs setup.
- Important symbols/config: iterates `BINDMODE` over `ifname` and `mac`; uses `create_cmdline_str()` from the helper lib and exposes received data in `/tmp/${TARGET}-${BINDMODE}`.
- Integration role: validates init-time/cmdline parsing and runtime message delivery for command-line-configured targets.
- Dependencies: `lib_netcons.sh`, `modprobe`, `rmmod`, `socat`.
- Risks: commented-out dependency check suggests this script may rely on environment being prevalidated elsewhere; unloading/reloading `netconsole` is disruptive.
- Study notes: complements `netcons_basic.sh` by covering a separate kernel configuration path (`init_netconsole()` flow).

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_fragmented_msg.sh`
- Purpose: validates netconsole message fragmentation/reassembly and preservation of userdata across fragments, with and without release-appending.
- Important symbols/config: large `USERDATA_VALUE`, generated long `MSG`, header parsing via `header_to_regex()` and `extract_msg()`.
- Integration role: receives the raw concatenated fragments, strips repeated netconsole headers, and checks that reconstructed body contains both message and userdata.
- Dependencies: `lib_netcons.sh`, `sed`, `grep`, `socat`, dynamic netconsole target.
- Risks: parsing assumes header syntax and delimiter layout stay stable; regexp construction is shell/sed fragile; test comments note exactly two headers in the captured sample path.
- Study notes: best place here to study wire-format expectations rather than only transport success.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_overflow.sh`
- Purpose: checks maximum userdata item capacity and failure on overflow.
- Important symbols/config: `MAX_USERDATA_ITEMS=256`, matching a constant in `drivers/net/netconsole.c`; creates entries under `${NETCONS_PATH}/userdata/`.
- Integration role: populates the configfs userdata tree through helper `set_user_data`, then directly tries one extra `mkdir` to ensure rejection.
- Dependencies: `lib_netcons.sh`, configfs-backed netconsole userdata support.
- Risks: hard-coded limit must track kernel source; failure is inferred from mkdir rejection, not from higher-level API behavior.
- Study notes: exercises configfs object-count enforcement rather than packet transmission.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_resume.sh`
- Purpose: verifies cmdline-configured netconsole targets disable when their interface disappears and automatically re-enable when it returns.
- Important symbols/config: `BINDMODE` loop over `ifname` and `mac`, saved source/destination MACs, explicit configfs exposure of `cmdline0`.
- Integration role: removes `netdevsim` to force target deactivation, recreates network state, restores MACs, waits for configfs `enabled/disabled` state transitions, then validates message delivery.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`, configfs, `socat`.
- Risks: target resumption by MAC requires device rename trick; relies on specific cmdline target naming (`cmdline0`); cleanup unloads `netconsole`.
- Study notes: valuable for lifecycle semantics of persisted targets, not just transmit correctness.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_sysdata.sh`
- Purpose: validates netconsole “sysdata” runtime metadata fields (`cpu`, `taskname`, `release`, `msgid`) and their enable/disable toggles.
- Important symbols/config: configfs knobs under `${NETCONS_PATH}/userdata/*_enabled`; three test phases with random CPU affinity via `taskset`.
- Integration role: toggles metadata emission, sends `/dev/kmsg` writes pinned to a CPU, then inspects the received file for expected key/value lines.
- Dependencies: `lib_netcons.sh`, `taskset`, `uname`, `socat`.
- Risks: matches literal `echo` as task name because the sender is `taskset -c ... echo`; string checks are format-sensitive; remove file/pkill sequencing must stay clean.
- Study notes: distinguishes runtime system-provided metadata from user-provided userdata.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_torture.sh`
- Purpose: stress test for netconsole under concurrent target toggling, target creation/deletion, interface flaps, and repeated `/dev/kmsg` writes.
- Important symbols/config: `ITERATIONS` default 150; fixed `FORMAT=extended`, `IP_VERSION=ipv6`; background helpers `toggle_netcons_target`, `create_and_delete_random_target`, `toggle_iface`.
- Integration role: designed more for bug finding under sanitizers/lockdep/kmemleak than for precise functional assertions.
- Dependencies: `lib_netcons.sh`, `netdevsim`, `netconsole`.
- Risks: intentionally racy and nondeterministic; success mostly means “did not blow up”; background jobs and configfs contention are central.
- Study notes: this is a robustness workload, not a strict behavioral spec.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/Makefile`
- Purpose: manifest for netdevsim driver selftests.
- Important symbols/config: `TEST_PROGS` lists devlink, ethtool, FIB, nexthop, psample, tc visibility, UDP tunnel tests; `TEST_FILES` includes shared `ethtool-common.sh`.
- Integration role: tells kselftest which scripts to ship/run.
- Risks: no build logic beyond inclusion of `../../../lib.mk`.
- Study notes: useful index of feature areas exercised through netdevsim.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink.sh`
- Purpose: broad devlink/netdevsim conformance test covering flash, params/defaults, regions, reload, netns migration, resources, info, health reporters, and function rate APIs.
- Important symbols/config: creates `netdevsim10` with 4 ports, uses debugfs under `/sys/kernel/debug/netdevsim/$DEV_NAME/` to inject behavior and validate internal state; `DL_HANDLE=netdevsim/netdevsim10`.
- Integration role: cross-checks devlink userspace operations against debugfs-backed simulated device state, often before and after `devlink dev reload`.
- Dependencies: `lib.sh`, `devlink`, `jq`, debugfs, netns support, netdevsim SR-IOV/rate features.
- Risks: very broad and stateful; many tests depend on specific devlink JSON schemas and debugfs filenames; failures can come from tool syntax support (`param default`, `resource scope`) rather than kernel logic.
- Study notes: this file is effectively a capability map for netdevsim’s devlink emulation, especially how debugfs knobs drive negative-path testing.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_in_netns.sh`
- Purpose: verifies a netdevsim devlink instance created inside a network namespace is visible there along with its ports/netdevs.
- Important symbols/config: creates `netdevsim10` with 4 ports in `testns1`, uses `devlink -N`.
- Integration role: asserts both `dev show` and per-port `netdev` names work correctly inside the namespace.
- Dependencies: `lib.sh`, `devlink`, `jq`, `ip netns`.
- Risks: setup writes `new_device` from inside `ip netns exec`; relies on namespace handling for bus control paths.
- Study notes: narrowly focused on namespace scoping rather than functional devlink operations.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink_trap.sh`
- Purpose: exercises devlink trap APIs against netdevsim, including trap/group actions, metadata, stats, policers, binding, and port/device deletion while packets are in flight.
- Important symbols/config: sources `devlink_lib.sh`; heavy use of debugfs fault injection (`fail_trap_drop_counter_get`, `fail_trap_group_set`, etc.); `DEVLINK_DEV=netdevsim/netdevsim1337`.
- Integration role: checks userspace-visible trap state/statistics and uses bring-up/down plus repeated device recreation to stress teardown paths.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `devlink`, `jq`, `udevadm`, debugfs.
- Risks: many tests assume exact trap taxonomy exposed by netdevsim; port/device delete tests intentionally never fail and serve mainly as crash/leak detection.
- Study notes: trap library helpers hide most JSON parsing; this script is a scenario catalog for devlink trap semantics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-coalesce.sh`
- Purpose: validates read/write behavior of netdevsim coalesce settings through ethtool.
- Important symbols/config: associative maps translate CLI option names to `ethtool -c` output labels; randomized 32-bit values are written to each supported setting.
- Integration role: compares expected state against current state after each `ethtool -C` update, then separately checks combined-line booleans `adaptive-rx`/`adaptive-tx`.
- Dependencies: `ethtool-common.sh`, `ethtool`, `awk`.
- Risks: parsing human-readable `ethtool -c` output is brittle; random values may exceed logical driver ranges but netdevsim appears to accept them.
- Study notes: compact example of using Bash associative arrays to normalize ethtool CLI/output naming mismatches.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-common.sh`
- Purpose: shared helper for netdevsim ethtool tests.
- Important symbols/config: random `NSIM_ID`, sysfs/debugfs paths, pass/error counters, `make_netdev()` to create a netdevsim instance, `check()` assertion helper.
- Integration role: centralizes device lifecycle and result counting for the standalone shell tests.
- Dependencies: `modprobe`, `udevadm`, `/sys/bus/netdevsim`.
- Risks: `make_netdev()` ignores its `old_netdevs` snapshot and simply lists the created device’s `net/` directory, so caller must ensure one new interface per device context.
- Study notes: nearly every netdevsim ethtool script depends on its cleanup trap and `check()` semantics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-features.sh`
- Purpose: checks that selected offload features are reported active and not fixed in ethtool JSON output.
- Important symbols/config: tests a short feature set (`tx-checksum-ip-generic`, `tx-scatter-gather`, `tx-tcp-segmentation`, `gso`, `gro`).
- Integration role: pure read-only validation of feature exposure.
- Dependencies: `ethtool-common.sh`, `ethtool --json`, `jq`.
- Risks: tied to exact JSON keys and feature names.
- Study notes: simplest netdevsim ethtool JSON test in the set.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-fec.sh`
- Purpose: validates Forward Error Correction configuration/reporting, JSON output, case-insensitive CLI parsing, multi-bit configurations, and error injection.
- Important symbols/config: derives the current “Configured” line prefix to tolerate ethtool CLI wording changes; uses debugfs `ethtool/get_err` and `set_err`.
- Integration role: confirms netdevsim FEC settings round-trip through both text and JSON ethtool interfaces and that invalid modes fail.
- Dependencies: `ethtool-common.sh`, `ethtool`, `jq`, debugfs.
- Risks: heavily coupled to ethtool text formatting; JSON path assumptions depend on ethtool version.
- Study notes: useful example of adapting a selftest to userspace wording churn while still checking semantics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-pause.sh`
- Purpose: verifies optional pause-statistics reporting in ethtool JSON output.
- Important symbols/config: toggles debugfs flags `report_stats_tx`/`report_stats_rx`, uses `ethtool -I --json -a` for stats-inclusive queries.
- Integration role: ensures absent stats appear as `null`/empty object and enabled fields appear with expected counts.
- Dependencies: `ethtool-common.sh`, recent ethtool with `--include-statistics`, `jq`.
- Risks: output shape differences across ethtool versions can break expectations.
- Study notes: clean illustration of “field absent vs present with values” testing in JSON APIs.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib.sh`
- Purpose: extensive FIB offload API test for IPv4/IPv6 add/replace/delete/replay/flush/error paths using netdevsim’s FIB notifier listener.
- Important symbols/config: delegates many core checks to `fib_offload_lib.sh`; uses debugfs `fib/fail_route_delete` and devlink resource sizing to force failures.
- Integration role: combines route operations in `testns1` with devlink reload/resource limits to validate offload bookkeeping and notifier rollback behavior.
- Dependencies: `lib.sh`, `fib_offload_lib.sh`, `devlink_lib.sh`, `ip`, `devlink`, debugfs.
- Risks: depends on helper library semantics not shown here; stateful resource resizing and two passes of `tests_run` under different `fib_notify_on_flag_change` settings amplify cleanup sensitivity.
- Study notes: error-path sections are the visible custom logic; they show how resource exhaustion is induced and how delete-failure leaks are probed indirectly.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib_notifications.sh`
- Purpose: validates route notification counts and flags (`rt_trap`, `rt_offload_failed`) for add/delete/replace/offload-failed cases in IPv4 and IPv6.
- Important symbols/config: monitors `ip monitor route` output into temp files; varies `fib_notify_on_flag_change` between 0/1/2.
- Integration role: checks userspace netlink notifications, not just route programming success, after operations against a netdevsim-backed namespace.
- Dependencies: `lib.sh`, `ip`, `devlink`, debugfs.
- Risks: string matching on `ip monitor` output is tool-format sensitive; uses sleeps and background monitor kill timing.
- Study notes: good reference for the meaning of `fib_notify_on_flag_change=2`: emit extra notifications only for offload-failed transitions.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/hw_stats_l3.sh`
- Purpose: tests device-requested/offload-requested hardware L3 stats exposure, failure rollback, counters, and monitoring across three netdevsim instances.
- Important symbols/config: three distinct simulated devices reloaded into `testns1`; debugfs `hwstats/<type>/enable_ifindex`, `disable_ifindex`, `fail_next_enable`.
- Integration role: cross-validates `ip -j stats show ... group offload` fields (`used`, `request`, packet counters) against netdevsim-side enablement.
- Dependencies: `lib.sh`, `ip`, `jq`, debugfs.
- Risks: multi-instance ordering assumption is explicit in rollback testing; sleeps are used to infer background counter increments.
- Study notes: this file is about two-party consent for hardware stats: the netdev and the driver both must opt in before `used=true`.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/nexthop.sh`
- Purpose: large nexthop offload API test covering single nexthops, regular groups, resilient groups, resource exhaustion, replace/delete behavior, timers, bucket migration, and replay.
- Important symbols/config: namespace-local `IP`/`DEVLINK`, resource path `nexthops`, many debugfs injections under `fib/`.
- Integration role: uses `ip nexthop` objects as the public API and checks both textual object state and resource occupancy; resilient-group tests inspect bucket-to-NH assignments.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `ip nexthop`, `devlink`, `jq`, debugfs.
- Risks: very stateful and time-based, especially idle/unbalanced timer tests; many expectations assume precise occupancy accounting by netdevsim.
- Study notes: one of the richer behavioral specs in this subset; the resilient-group timer tests are especially valuable for understanding migration semantics.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/peer.sh`
- Purpose: tests netdevsim peer-linking between two devices across namespaces, including argument validation, carrier behavior, and actual packet delivery.
- Important symbols/config: uses sysfs control files `new_device`, `del_device`, `link_device`, `unlink_device`; stores namespace FDs and ifindexes to build link commands.
- Integration role: validates both control-plane linking/unlinking and data-plane connectivity via `socat` TCP transfer.
- Dependencies: `lib.sh`, `netdevsim`, `ip netns`, `socat`, `udevadm`.
- Risks: manual shell error handling rather than shared kselftest helpers; temp file and background `socat` cleanup are ad hoc.
- Study notes: unlike many scripts here, this one is mostly standalone and exercises a very specific netdevsim sysfs API.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/psample.sh`
- Purpose: checks psample packet generation, group number changes, and optional metadata fields from netdevsim.
- Important symbols/config: debugfs under `psample/` controls `enable`, `group_num`, `in_ifindex`, `out_ifindex`, `out_tc`, occupancy, and latency knobs; captures `psample` userspace output to a temp file.
- Integration role: enables periodic sampled packets in the namespace and validates that userspace sees the configured metadata.
- Dependencies: `lib.sh`, `devlink_lib.sh`, `psample` userspace tool, debugfs.
- Risks: capture relies on timeout and textual `psample` output format; metadata presence/absence is string-matched.
- Study notes: concise example of how netdevsim synthesizes sampled packets for control-plane validation.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/tc-mq-visibility.sh`
- Purpose: validates visibility/count of child qdiscs under `mq` and `mqprio` roots as queue counts change.
- Important symbols/config: helper `n_children()` counts qdisc lines minus root; tests queue reconfiguration both before and after interface up, plus grafted real child qdiscs.
- Integration role: ensures qdisc topology tracks dynamic queue-count changes from `ethtool -L`.
- Dependencies: `ethtool-common.sh`, `tc`, `ethtool`.
- Risks: counting output lines from `tc qdisc show` is formatting-sensitive; one test depends on replacement of default child qdiscs.
- Study notes: focused on tc/userspace visibility, not packet behavior.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/udp_tunnel_nic.sh`
- Purpose: exhaustive netdevsim UDP tunnel NIC offload test covering VXLAN/GENEVE registration tables, overflow, replacement/vacancy, feature toggles, reset notifications, shared tables, static IANA entries, and injected errors.
- Important symbols/config: debugfs table files `udp_ports/table0/1`, many feature knobs (`udp_ports_open_only`, `udp_ports_sync_all`, `udp_ports_ipv4_only`, `udp_ports_shared`, resets, injected errors), encoded entries via `mke(port,type)`.
- Integration role: creates tunnel devices, observes hardware registration tables directly in debugfs and optionally via `ethtool --show-tunnels`, and checks synchronization under many lifecycle events.
- Dependencies: `ip`, `ethtool`, `netdevsim`, VXLAN/GENEVE/udp_tunnel modules, debugfs.
- Risks: by far the most stateful shell script here; uses retries for async workqueue convergence; broad coverage means failures can come from modules, feature flags, or cleanup drift.
- Study notes: the key abstraction is the two hardware tables: table0 for VXLAN-family, table1 for GENEVE/VXLAN-GPE sharing, with overflow semantics explicitly tested.

## `sources/bpf-next/tools/testing/selftests/drivers/net/netpoll_basic.py`
- Purpose: attempts to force `netpoll_poll_dev()` execution during netconsole transmission under congestion, then confirms it via bpftrace.
- Important symbols/config: manipulates queue counts and ring sizes with ethtool, configures dynamic netconsole targets in configfs, starts background traffic (`GenerateTraffic`), and tracks `@hits` from `kprobe:netpoll_poll_dev`.
- Integration role: combines infrastructure setup, stress generation, and observability to cover a historically untested TX-side netpoll poll path.
- Dependencies: `lib.py`, `bpftrace`, `ethtool`, configfs netconsole, `/dev/kmsg`, `NetDrvEpEnv`.
- Risks: explicitly environment/driver dependent and may xfail/skip; many timing heuristics (`sleep`, retries, iteration counts) are empirical.
- Study notes: more of an opportunistic reproduction harness than a deterministic unit test.

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/basic_qos.sh`
- Purpose: tests Ocelot QoS classification by port default priority, trusted VLAN PCP, and DSCP mappings for IPv4 and IPv6.
- Important symbols/config: fixed 4-port topology, `dcb app` for default/dscp priority config, VLAN 100 with ingress/egress QoS maps, ethtool per-TC counters `rx_green_prio_<tc>`.
- Integration role: sends pings with configured TOS or VLAN PCP and checks hardware counters on `swp1` for expected traffic class.
- Dependencies: `tc_common.sh`, `lib.sh`, `dcb`, `ethtool`, `ping`.
- Risks: assumes Ocelot-specific counter names; DSCP-to-TC expectations are partly driven by current DCB config, so cleanup matters.
- Study notes: good functional map of the ingress classification precedence being tested: VLAN PCP vs DSCP vs port default.

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/psfp.sh`
- Purpose: validates Ocelot PSFP gate control behavior using time-aware scheduled traffic.
- Important symbols/config: `PSFP()` returns chain 30000, gate schedule alternates OPEN/CLOSE every 5 ms within a 10 ms cycle, uses `isochron`, `ptp4l`, `phc2sys`, and ETF offload on priority 6.
- Integration role: installs an ingress gate action in hardware, synchronizes clocks, transmits scheduled VLAN traffic, and checks whether packets are received only in the OPEN slot.
- Dependencies: `tc_common.sh`, `lib.sh`, `tsn_lib.sh`, `ptp4l`, `phc2sys`, `isochron`, `tc`, `bridge`.
- Risks: highly time-sync sensitive; comments note hardware/topology assumptions; failures may stem from synchronization drift rather than gate logic.
- Study notes: this is the timing-heavy TSN test in the subset; the debug helpers explain how to inspect wrongly dropped/received packets.

## `sources/bpf-next/tools/testing/selftests/drivers/net/ocelot/tc_flower_chains.sh`
- Purpose: tests Ocelot TC flower offload across driver-specific chain numbering for VCAP IS1/IS2/ES0 stages, including VLAN push/pop/modify and skb priority.
- Important symbols/config: chain encoders `IS1()`, `IS2()`, `ES0()`, plus `create_tcam_skeleton()` that programs mandatory GOTO skeleton rules through fixed pipeline stages.
- Integration role: builds the hardware TCAM pipeline explicitly, then installs action rules into the correct lookup chains and validates observable traffic transformations/counters.
- Dependencies: `tc_common.sh`, `lib.sh`, `tcpdump`, `$MZ`, `bridge`, `tc`, `ethtool`.
- Risks: chain numbering is hardware/driver specific and must stay consistent with comments; offload depends on mandatory prior GOTOs being present.
- Study notes: the large pipeline comment is the important conceptual content; this script documents how Linux chains map onto Ocelot VCAP lookup topology.

## `sources/bpf-next/tools/testing/selftests/drivers/net/ping.py`
- Purpose: endpoint connectivity regression test across IPv4/IPv6, TCP, checksum offload on/off, and multiple XDP attachment modes.
- Important symbols/config: `NetDrvEpEnv`, `EthtoolFamily`, helpers for toggling checksum offload and attaching `xdp_dummy.bpf.o` in generic/native/offload and single-/multi-buffer variants; `no_sleep` disables long waits for veth/netdevsim.
- Integration role: repeatedly perturbs the local interface mode and then verifies ping plus large TCP transfers in both directions.
- Dependencies: `lib.py`, `ping`, `socat`, `ethtool`, `ip`, compiled `xdp_dummy.bpf.o`.
- Risks: broad exception handling sometimes converts unsupported features into skips; `time.sleep(10)` heuristics make the test slow and environment sensitive on real hardware.
- Study notes: this is a mode-matrix test rather than protocol logic; `_schedule_checksum_reset()` and `defer()` are central to safe cleanup.
