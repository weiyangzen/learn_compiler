## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_inq.c`
- Purpose: standalone selftest binary for `TCP_INQ`/`TCP_CM_INQ` behavior over MPTCP and plain TCP, including queued-byte ioctls and FIN accounting.
- Important symbols/config: global `pf`, `proto_tx`, `proto_rx` select IPv4/IPv6 and TCP vs MPTCP on each side; `parse_opts()` accepts `-6`, `-t tcp|mptcp`, `-r tcp|mptcp`; `server()` enables `TCP_INQ` on the accepted socket.
- Key mechanics: parent forks server/client and coordinates them with an `AF_UNIX` datagram socket; `wait_for_ack()` polls `TIOCOUTQ` and `SIOCOUTQNSD`; `process_one_client()` checks `FIONREAD`, `recvmsg()` control data, large-transfer drain behavior, and EOF/FIN semantics; `get_tcp_inq()` extracts `TCP_CM_INQ` from ancillary data.
- Dependencies: libc/POSIX sockets, `getrandom()`, `ioctl()`, Linux `TCP_INQ`, `TCP_CM_INQ`, `FIONREAD`, `TIOCOUTQ`, `SIOCOUTQNSD`, and MPTCP protocol constants.
- Integration role: called by `mptcp_sockopt.sh` as the focused validation binary for TCP-in-queue support under multiple protocol combinations and address families.
- Risks: timing-sensitive polling loops (`sleep`/`nanosleep`, `alarm(15)`), assert-driven failure handling, and hard-coded loopback port `15432` make it brittle under slow or unusual kernels.
- Study notes: `xgetaddrinfo()` retries with `IPPROTO_TCP` on `EAI_SOCKTYPE`, which is a compatibility path for systems whose resolver metadata does not understand `IPPROTO_MPTCP`; the final FIN is expected to leave `tcp_inq == 1`.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_join.sh`
- Purpose: main MPTCP path-manager/selftest orchestrator; it creates namespaces, configures endpoints/filters, runs transfers, and validates a very large matrix of JOIN, ADD_ADDR, RM_ADDR, fallback, backup, fullmesh, userspace-PM, checksum, and error-path behaviors.
- Important symbols/config: global temp files and namespace state (`ns1`, `ns2`, `evts_ns*`), protocol tools (`iptables`, `ip6tables`), timeouts, and many per-test knobs (`addr_nr_ns*`, `test_linkfail`, `speed`, `sflags`, `fullmesh`, `fastclose`, checksum/failure counters). `all_tests_sorted` defines the CLI-addressable subtest groups and execution order.
- Key mechanics: `reset*()` variants rebuild per-test state and optionally enable cookies/events/checksum/failure rules; `do_transfer()` launches `./mptcp_connect` in both namespaces, applies dynamic PM endpoint changes via `pm_nl_*`, waits for completion, captures `nstat`, and validates file transfers; the numerous `chk_*` helpers compare kernel counters and `ss` output against expected MPTCP state.
- Dependencies: heavily relies on `mptcp_lib.sh`, `./mptcp_connect`, `./pm_nl_ctl`, `ip`, `tc`, `ss`, `nstat`, `iptables`/`ip6tables`, `tcpdump`, and kernel MPTCP counters/symbols/sysctls.
- Integration role: this is the highest-level scenario driver for selftests in this directory; it consumes the shared shell library abstractions and exercises both kernel PM and userspace PM APIs.
- Risks: very stateful global-variable design, extensive timing/sleep heuristics, environment-sensitive counter expectations, and shell pipelines/subshells make failures hard to localize; many tests gate on `/proc/kallsyms` symbol names, so backports/renames can change behavior.
- Study notes: useful entry points are `reset()`, `run_tests()`, `do_transfer()`, `pm_nl_set_endpoint()`, then the `chk_*` validators; the script tolerates some retransmission-induced overcounts and marks some scenarios flaky rather than strictly failing.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_lib.sh`
- Purpose: shared shell support library for the MPTCP selftests, covering result formatting, TAP reporting, feature gating, namespace setup, counter collection, PM command abstraction, and event capture.
- Important symbols/config: exported KSFT codes, event IDs (`MPTCP_LIB_EVENT_*`), address family constants, TAP/subtest state (`MPTCP_LIB_SUBTESTS`, `MPTCP_LIB_TEST_COUNTER`), color configuration, and the `MPTCP_LIB_IP_MPTCP` switch choosing `ip mptcp` vs `pm_nl_ctl`.
- Key mechanics: `mptcp_lib_result_*()` builds TAP lines with elapsed time; `mptcp_lib_check_*()` gates on files/tools/kallsyms/kernel version; `mptcp_lib_nstat_*()` snapshots TCP/MPTCP counters; `mptcp_lib_pm_nl_*()` normalizes endpoint/limit operations across the two backends; `mptcp_lib_events()` spawns `./pm_nl_ctl events`.
- Dependencies: `../lib.sh` for namespace helpers and `wait_local_port_listen`, plus standard Linux tools (`ip`, `ss`, `nstat`, `ps`, `kill`, `dd`) and procfs/sysctls.
- Integration role: foundational glue for all shell-based MPTCP tests in this subset; it centralizes output semantics and backend differences so test scripts can stay scenario-focused.
- Risks: many helpers exit the whole test on missing prerequisites; `/tmp/${ns}.*` is a shared naming scheme; string parsing of `ss`, `nstat`, and event logs is format-sensitive.
- Study notes: the most important abstractions are `mptcp_lib_pm_nl_*`, `mptcp_lib_get_counter()`, `mptcp_lib_result_print_all_tap()`, and `mptcp_lib_verify_listener_events()`; understanding the `ip mptcp`/`pm_nl_ctl` dual path explains most conditional formatting code.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.c`
- Purpose: C selftest binary for `SOL_MPTCP` socket options, verifying `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`, and ordinary `IP_TOS` behavior on MPTCP sockets.
- Important symbols/config: local fallback definitions for `struct mptcp_info`, `struct mptcp_subflow_data`, `struct mptcp_full_info`, and option numbers allow building against older headers; `struct so_state` stores baseline and delta observations across repeated `getsockopt()` calls.
- Key mechanics: client/server exchange data over loopback and synchronize with a pipe; `do_getsockopt_bogus_sf_data()` stress-tests ABI validation and forward-compat truncation rules; `do_getsockopt_*()` functions verify counter deltas, subflow counts, address reflection, and array sizing semantics.
- Dependencies: Linux MPTCP socket API, `struct tcp_info`, standard sockets, loopback networking, and the kernel’s implementation of the MPTCP getsockopt ABI.
- Integration role: invoked by `mptcp_sockopt.sh` inside a namespace sandbox to validate the kernel/userspace ABI independently from the larger shell scenarios.
- Risks: assert-heavy and timing-sensitive; assumes exactly one subflow and specific byte-accounting/FIN behavior, so it is tightly coupled to current ABI semantics.
- Study notes: the most ABI-relevant pieces are the size-negotiation checks in `do_getsockopt_bogus_sf_data()` and the fallback struct definitions guarded by `#ifndef`; those show how userspace is expected to tolerate kernel/header skew.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.sh`
- Purpose: shell harness for three related checks: marked-subflow transfers, `mptcp_sockopt` ABI tests, and `mptcp_inq` TCP_INQ tests.
- Important symbols/config: namespace trio `ns1/ns2/ns_sbox`, per-family `iptables`/`ip6tables` filtering, fixed port `12001`, and `-i` backend switch via `mptcp_lib_set_ip_mptcp`.
- Key mechanics: `init()` creates four veth pairs between `ns1`/`ns2`, seeds both sides with signal endpoints and high PM limits, and installs mark-based OUTPUT rules that drop unmarked TCP packets; `do_transfer()` runs `./mptcp_connect` with `-M` marks and optional `TCPINQ` cmsgs, checks file integrity, then ensures all expected packets carried the mark by inspecting iptables counters.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `./mptcp_sockopt`, `./mptcp_inq`, `ip`, `iptables`, `ip6tables`, kernel MPTCP/TCP_INQ support, and namespace setup helpers.
- Integration role: narrower than `mptcp_join.sh`; it packages socket-option and ancillary-data validation with a simpler multi-address transfer environment.
- Risks: relies on iptables OUTPUT counter formatting, mark propagation through `mptcp_connect`, and kallsyms symbol presence (`mptcp_diag_fill_info$`, `mptcp_ioctl$`) to decide whether tests are meaningful.
- Study notes: `add_mark_rules()` explains the policy being tested: every MPTCP-originated TCP packet should be explicitly marked; `do_tcpinq_tests()` mixes TCP and MPTCP endpoints to probe feature plumbing rather than only pure-MPTCP traffic.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/pm_netlink.sh`
- Purpose: black-box CLI test for the path-manager netlink control surface, exercised either through `pm_nl_ctl` or `ip mptcp`.
- Important symbols/config: single namespace `ns1`, shared stderr temp file `err`, backend-sensitive formatters `format_limits()` and `format_endpoints()`, and wrapper functions (`add_endpoint`, `set_limits`, `show_endpoints`, etc.) that all target the same namespace.
- Key mechanics: `check()` runs a command, compares stdout to an expected string via `mptcp_lib_check_output()`, and records TAP results; the test sequence covers default dumps, add/get/delete/flush semantics, duplicate addresses, hard limits, explicit IDs, wraparound allocation, and flag changes including `backup` and optionally `fullmesh`.
- Dependencies: `mptcp_lib.sh`, `ip`, optionally `./pm_nl_ctl`, and kernel support for MPTCP PM netlink.
- Integration role: focused regression suite for endpoint/limit CRUD semantics and output formatting, complementary to the larger data-transfer scenarios.
- Risks: very output-format sensitive; backend differences are normalized only for expected text, so any CLI output change can break tests without a kernel behavior change.
- Study notes: compare `format_endpoints()`/`format_limits()` with `mptcp_lib_pm_nl_format_endpoints()` to understand how the script hides backend differences; the `mptcp_lib_expect_all_features` path tightens default-limit assertions.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/pm_nl_ctl.c`
- Purpose: low-level userspace control tool for the MPTCP generic-netlink path manager API; it acts as both test helper and reference client for endpoint, limits, event, announce/remove, and subflow operations.
- Important symbols/config: command dispatcher in `main()`, generic-netlink family resolution via `resolve_mptcp_pm_netlink()`, and per-command builders such as `add_addr()`, `announce_addr()`, `remove_addr()`, `csf()`, `dsf()`, `set_flags()`, `get_set_limits()`, `capture_events()`.
- Key mechanics: requests are manually assembled into netlink/genetlink messages using `init_genl_req()` plus nested `rtattr`s; `do_nl_req()` sends and optionally receives replies, with `nl_error()` decoding extended ACKs; `capture_events()` joins the MPTCP PM multicast group and prints parsed events in a grep-friendly `key:value` line format.
- Dependencies: Linux generic netlink and `linux/mptcp.h`, rtnetlink attribute macros, socket APIs, `inet_pton`/`inet_ntop`, and interface index helpers.
- Integration role: core binary backend for most shell tests when not using `ip mptcp`; its stdout format is intentionally consumed by parsers in `mptcp_lib.sh`, `pm_netlink.sh`, `userspace_pm.sh`, and `mptcp_join.sh`.
- Risks: hand-built netlink messages are ABI-sensitive; many parsers assume fixed textual output; some argument parsing mutates strings with `strtok()`, and several commands exit on malformed input rather than returning structured errors.
- Study notes: `capture_events()` and `print_addr()` are the main text-format contracts; `add_addr()`/`set_flags()` show kernel flag validation rules such as rejecting `signal+fullmesh` and requiring `signal` when a port is supplied.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/simult_flows.sh`
- Purpose: throughput-oriented selftest for simultaneous MPTCP subflow usage under different bandwidth/delay asymmetries.
- Important symbols/config: three namespaces (`ns1`, `ns2`, `ns3`), optional `tcpdump` capture, dynamic `slack` adjustment for debug kernels, and a larger `MPTCP_LIB_TEST_FORMAT` to fit descriptive scenario names.
- Key mechanics: `setup()` builds a two-path sender (`ns1`) through router `ns2` to receiver `ns3`, enables one extra subflow on `ns1`, and prepares large/small zero-filled files; `run_test()` applies `tc netem` shaping to both paths, computes a runtime budget from file size and aggregate bandwidth, then calls `do_transfer()` in both directions using `./mptcp_connect -j`.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `ip`, `tc`, `tcpdump`, procfs kallsyms, and namespace routing/forwarding.
- Integration role: complements feature/counter tests with a scheduler/performance smoke test that checks whether aggregated paths actually carry bidirectional data under path asymmetry.
- Risks: performance/timing based; success depends on environment speed, qdisc behavior, and kernel debug instrumentation, which is why one case is explicitly marked flaky and `slack` is auto-inflated for debug-ish kernels.
- Study notes: the rate/delay matrix is the essence here; `do_transfer()` only checks end-to-end file integrity and timeout, not exact per-path byte split, so this is a coarse functional/performance validation rather than a precise scheduler benchmark.

## `sources/bpf-next/tools/testing/selftests/net/mptcp/userspace_pm.sh`
- Purpose: end-to-end test of the userspace path-manager mode (`net.mptcp.pm_type=1`), validating emitted events and control actions such as announce/remove, subflow create/destroy, MP_PRIO, and listener lifecycle.
- Important symbols/config: namespace pair `ns1/ns2`, event files/PIDs, stored connection tokens/ports for both IPv4 and IPv6 sessions, randomized address IDs, and event constants copied from `mptcp_lib.sh` into shorter local names.
- Key mechanics: script initializes userspace PM mode, creates one veth link with multiple v4/v6 addresses, captures PM events with `mptcp_lib_events()`, establishes long-lived v4 and v6 MPTCP connections via `./mptcp_connect`, then drives `./pm_nl_ctl` commands and validates the resulting event fields with `verify_announce_event()`, `verify_remove_event()`, `verify_subflow_events()`, and `verify_listener_events()`.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `./pm_nl_ctl`, `ip`, kernel `/proc/sys/net/mptcp/pm_type`, event support in the PM netlink API, and namespace helpers.
- Integration role: this is the dedicated userspace-PM scenario suite, exercising per-connection token-based management rather than the global kernel PM endpoint tables used elsewhere.
- Risks: event-order and timing sensitivity (`sleep 0.5`, fixed waits), persistent background listener/client/server processes, and dependence on exact event-field formatting from `pm_nl_ctl events`.
- Study notes: `make_connection()` is the setup hub because it captures tokens, client source ports, and server-side flags from netlink events; most later tests reuse those values rather than rediscovering connection state.
