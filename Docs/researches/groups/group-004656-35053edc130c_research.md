## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_mdb.sh`
Purpose: large VXLAN MDB selftest covering control-plane UAPI and data-plane forwarding for IPv4/IPv6 underlays and overlays.

Important symbols/config:
- `CONTROL_PATH_TESTS`, `DATA_PATH_TESTS`, `TESTS` partition the suite.
- `setup_common_ns()` builds the reusable topology: `br0`, VLAN SVIs `br0.10/.20/.4000`, external `vx0` with `vnifilter`, VLAN-to-VNI mapping `10->10010`, `20->10020`, `4000->14000`, and bridge `vlan_tunnel on`.
- `log_test()`, `run_cmd()`, `tc_check_packets()` are the local assertion/execution primitives.

Dependencies:
- `lib.sh` for namespace helpers and `ksft_skip`.
- Runtime tools: `ip`, `bridge`, `tc`, `jq`, `mausezahn`.

Integration role:
- `basic_common()`, `star_g_common()`, `sg_common()`, `dump_common()`, `flush()` exercise `bridge mdb` add/replace/get/del/flush behavior and error handling.
- Data-path helpers use `tc flower` counters plus `mausezahn` traffic to validate encapsulation parameters, `(*,G)` include/exclude behavior, P2MP delivery, egress VNI translation, all-zeros catchall MDB entries, MDB/FDB interaction, and a long-running churn test (`mdb_torture_common()`).

Risks:
- Heavy timing dependence: `sleep 5` after setup and `sleep 0.1` before reading `tc` stats.
- `run_cmd()` uses `eval`, so correctness depends on carefully composed command strings.
- Many checks assume exact `bridge` exit codes (`254`, `255`).
- Visible typo in `star_g_common()`: `bridge ... get dev vx0 grep grp ...` likely breaks one lookup case.

Study notes:
- Good reference for VXLAN MDB semantics around `src_vni`, optional `vni`/`dst_port`/`via`, implicit `(S,G)` entries from `(*,G)` source lists, and catchall `grp 0.0.0.0` / `grp ::`.
- `dump_common()` is a scale test of dump marker correctness, not just functionality.

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_nh.sh`
Purpose: validates VXLAN FDB nexthop-group integration.

Important symbols/config:
- `basic_tx_common()` builds a `dummy1` egress path, creates `ip nexthop ... fdb` objects (`id 1`, group `id 10`), binds a static FDB entry on `vx0` with `nhid 10`, then checks both nexthop stats and egress `tc` stats.
- `learning()` and `proxy_common()` are crash/regression tests for learning refresh and ARP/ND proxy paths when the FDB target is a nexthop group.

Dependencies:
- `lib.sh` for `setup_ns`, `cleanup_all_ns`, `busywait`, `until_counter_is`, `check_err`, `log_test`, `tc_rule_handle_stats_get`, `require_command`.
- Tools: `mausezahn`, `arping`, `ndisc6`, `jq`.

Integration role:
- Confirms kernel paths that previously assumed ordinary remote destinations also behave with `nhid`-backed FDB entries.

Risks:
- `learning()` and proxy tests mainly assert “kernel does not crash”; they do not deeply validate datapath correctness.
- JSON field assumptions in `nh_stats_get()` tie the test to specific `iproute2` output structure.

Study notes:
- The core contract here is that VXLAN FDB entries may reference nexthop groups and still update stats / survive special control paths.

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_nolocalbypass.sh`
Purpose: checks VXLAN `[no]localbypass` behavior when the remote VTEP is local.

Important symbols/config:
- `setup()` creates one namespace with `vx0` (`nolarning`, local `198.51.100.1`) and `vx1` on a different UDP port.
- `nolocalbypass()` installs an FDB entry on `vx0` targeting `192.0.2.1:4790`, sets `tc` ingress filters on `vx1` and on `lo`, and toggles `localbypass`/`nolocalbypass` via `ip link set dev vx0 type vxlan ...`.
- JSON link dumps via `jq` verify the `localbypass` flag state.

Dependencies:
- `lib.sh` for namespace setup/cleanup and `ksft_skip`.
- Tools: `ip`, `bridge`, `mausezahn`, `jq`, `tc`.

Integration role:
- Verifies whether encapsulated packets short-circuit into a local VXLAN device or traverse the underlay/loopback path.

Risks:
- Counter-based assertions depend on short sleeps and exact packet counts.
- Like other shell tests here, `run_cmd()` uses `eval`.

Study notes:
- The negative case is encoded by dropping UDP/4790 on `lo`: with `nolocalbypass`, packets should hit that path and never reach `vx1`.

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_under_vrf.sh`
Purpose: end-to-end VXLAN connectivity test with the underlay moved into a non-default VRF.

Important symbols/config:
- Four namespaces: two “hypervisors” (`hv_1`, `hv_2`) and two “VMs” (`vm_1`, `vm_2`).
- `setup-hv-networking()` creates `vrf-underlay`, `br0`, and `vxlan0` bound to `veth0`.
- `setup-vm()` attaches per-VM veths to the hypervisor bridge.
- Static all-zero FDB entries on `vxlan0` provide remote VTEP reachability.

Dependencies:
- `lib.sh` for `setup_ns` / `cleanup_ns`.
- Standard `ip`, `bridge`, `ping`.

Integration role:
- Validates that VXLAN keeps working when the underlay interface is first in the default VRF, then enslaved to `vrf-underlay` and `vxlan0` is cycled down/up.

Risks:
- Minimal harnessing: no explicit skip/version checks, no per-test isolation, `set -e` makes it fail-fast.
- The test only checks basic ping reachability, not finer routing or VRF corner cases.

Study notes:
- The important behavior is the rebind sequence: `link set veth0 vrf ...`, then `vxlan0 down/up`.

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_vnifiltering.sh`
Purpose: exercises VXLAN VNI-filtering UAPI and datapath, including metadata VXLAN, per-VNI remote/group configuration, and mixed traditional/metadata deployments.

Important symbols/config:
- `TESTS` includes both API-only and several datapath variants.
- `setup-vm()` is the key constructor. It parses a compact `VATTRS` DSL:
  - `<vid>-<family>-<localip>-<group/remote>-<vtype>-<dstport>`
  - `vtype` selects traditional, `metadata`, `vnifilter`, or `vnifilterg`.
- For metadata/vnifilter devices it enables `external`, `vnifilter`, `vlan_tunnel on`, `bridge vlan ... tunnel_info`, and `bridge vni add ...`.

Dependencies:
- `lib.sh` for namespace cleanup/setup and waiting helpers.
- Tools: `ip`, `bridge`, `ping`.

Integration role:
- `vxlan_vnifilter_api()` checks creation/update constraints and immutability of the `vnifilter` flag.
- Datapath tests build tenant-separated bridges/VMs and verify connectivity with default remotes, per-VNI remotes, multicast groups, and mixed traditional/non-filtering VXLAN devices.

Risks:
- Visible bug: several calls use `check_hv_connectivity hv2addr1 hv2addr2` instead of `$hv2addr1 $hv2addr2`.
- `usage` is referenced in option parsing but not defined in the visible file.
- `setup-hv-networking()` call signatures are inconsistent; some callers pass extra unused arguments.
- `setup-vm()` parsing is brittle because it splits fields with `awk -F'-'`.

Study notes:
- This file is mainly a reference for how bridge VLAN tunnel mapping and `bridge vni` interact with collect-metadata VXLAN devices.

## `sources/bpf-next/tools/testing/selftests/net/tfo.c`
Purpose: tiny client/server helper used by passive TCP Fast Open tests.

Important symbols/config:
- Global config: `cfg_server`, `cfg_client`, `cfg_port`, `cfg_addr`, `cfg_outfile`.
- `parse_address()` accepts IPv6 or converts IPv4 into an IPv4-mapped IPv6 address in `sockaddr_in6`.
- `run_server()` enables `TCP_FASTOPEN`, accepts one connection, reads `SO_INCOMING_NAPI_ID`, consumes one payload read, and writes the NAPI ID to `cfg_outfile`.
- `run_client()` uses `sendto(..., MSG_FASTOPEN, ...)` on an unconnected socket.

Dependencies:
- Standard socket APIs plus `TCP_FASTOPEN` and `SO_INCOMING_NAPI_ID`.

Integration role:
- Provides the observable side effect for `tfo_passive.sh`: the accepted passive-TFO socket should report a nonzero incoming NAPI ID.

Risks:
- No explicit validation that exactly one of `-s` or `-c` was supplied.
- Server mode effectively requires `-o`, but that is only enforced indirectly by `fopen()`.
- The read result is ignored beyond failure/non-failure.

Study notes:
- The IPv6 socket choice is deliberate so one codepath can handle both IPv6 and IPv4-mapped addresses.

## `sources/bpf-next/tools/testing/selftests/net/tfo_passive.sh`
Purpose: end-to-end passive TFO test using `netdevsim` devices linked across namespaces.

Important symbols/config:
- Creates two random netdevsim instances via sysfs (`new_device`), discovers their netdev names, moves them into `nssv` and `nscl`, assigns `SERVER_IP` / `CLIENT_IP`, and enables `net.ipv4.tcp_fastopen=519` on the server namespace.
- Uses namespace file descriptors plus per-netdev ifindexes to link the two netdevsim ports through `/sys/bus/netdevsim/link_device`.
- Runs `./tfo -s ...` under `timeout`, then `./tfo -c ...`, reads the server’s output file, and requires a nonzero NAPI ID.

Dependencies:
- `lib.sh` for `wait_local_port_listen`.
- `tfo` helper binary, `modprobe`, `udevadm`, sysfs access to `netdevsim`.

Integration role:
- Verifies that passive TFO connections on linked simulated NICs expose a valid incoming NAPI context.

Risks:
- Cleanup is mostly manual; there is no trap for all early-failure paths.
- Only one netdevsim device ID is explicitly deleted before unloading the module.
- Assumes `./tfo` is built in the current working directory.

Study notes:
- The test’s real target is not TFO data correctness, but socket metadata: accepted passive-TFO sockets should not report NAPI ID `0`.

## `sources/bpf-next/tools/testing/selftests/net/timestamping.c`
Purpose: diagnostic/demo program for Linux socket timestamping, especially around PTP multicast traffic.

Important symbols/config:
- Hardcoded PTP payloads: `sync` (PTPv1) and `sync_v2` (PTPv2).
- CLI enables combinations of `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, `SO_TIMESTAMPING` flags, `SIOCGSTAMP`, `SIOCGSTAMPNS`, `IP_MULTICAST_LOOP`, and `PTPV2`.
- `sendpacket()` transmits one multicast PTP event message.
- `printpacket()` decodes ancillary data for `SO_TIMESTAMP*`, `IP_RECVERR`, and `IP_PKTINFO`.
- `main()` configures HWTSTAMP via `SIOCSHWTSTAMP`, binds UDP port `319`, joins `224.0.1.130`, and loops forever sending every 5 seconds while polling both normal data and the error queue.

Dependencies:
- Timestamping UAPI headers: `linux/net_tstamp.h`, `linux/errqueue.h`, `linux/sockios.h`.
- Driver support for `SIOCSHWTSTAMP` if hardware timestamping is requested.

Integration role:
- More of a developer exerciser than an automated selftest; it demonstrates the kernel/user ABI for timestamp delivery.

Risks:
- IPv4-only and infinite-looping.
- Assumes the interface has an IPv4 address and may fail on drivers that reject certain hwtstamp transitions.
- Output is informational, not pass/fail structured.

Study notes:
- Good source for ancillary-message layouts and the distinction between regular receive timestamps and TX/error-queue timestamp reporting.

## `sources/bpf-next/tools/testing/selftests/net/tls.c`
Purpose: very broad kselftest harness for kernel TLS ULP behavior across setup, data I/O, control records, rekeying, splice/sendfile paths, error handling, and multiple cipher/version combinations.

Important symbols/config:
- `TLS_PAYLOAD_MAX_LEN` is the key record-size constant (`16384`).
- `tls_crypto_info_keys` wraps all supported cipher-specific `tls12/13` crypto info structs; `tls_crypto_info_init()` selects the right struct size and metadata.
- `ulp_sock_pair()` creates a connected TCP pair and installs `TCP_ULP="tls"`; if the kernel lacks TLS ULP it marks `notls` instead of hard-failing.
- Control-record helpers: `tls_send_cmsg()`, `__tls_recv_cmsg()`, `tls_recv_cmsg()`.

Dependencies:
- `linux/tls.h`, `linux/tcp.h`, `kselftest_harness.h`, and extensive socket/file syscalls (`sendfile`, `splice`, `vmsplice`, `poll`, `epoll`, `fork`, etc.).
- `/proc/sys/crypto/fips_enabled` is read in a constructor to skip non-FIPS-compliant variants.

Integration role:
- `tls_basic` covers baseline behavior, bad ciphers, sequence wrap, and simple rekey/disconnect cases.
- `tls` fixture variants cover TLS 1.2/1.3 with AES-GCM, CHACHA20, SM4, AES-CCM, ARIA, plus `TLS_RX_EXPECT_NO_PAD`.
- Tests cover send/recv/sendmsg, `MSG_MORE`/`MSG_EOR`, sendfile/splice, peeking, blocking/nonblocking, multi-process readers/writers, shutdown, getsockopt, TLS 1.3 KeyUpdate/rekey, v6 behavior, prequeue/data-steal corner cases.
- `zero_len` injects raw AES-CCM ciphertext to validate zero-length control/data record handling.
- `tls_err` builds malformed/partial/auth-broken record streams to verify errors like `EMSGSIZE`, `EBADMSG`, readiness behavior, and timeout handling.
- Standalone tests also cover `TLS_TX_MAX_PAYLOAD_LEN`, non-established sockets, and `TLS_RX_EXPECT_NO_PAD`.

Risks:
- Large concurrency/timing surface: many forked tests and readiness assertions can be environment-sensitive.
- Some tests intentionally depend on internal TLS recordization behavior and exact errno values.
- The `notls` path skips many checks, so missing kernel TLS support reduces coverage rather than failing.

Study notes:
- This file is a strong executable specification of kTLS UAPI contracts: control-message record typing, rekey ordering, record-boundary semantics for peek/splice/poll, and error propagation on malformed ciphertext.
