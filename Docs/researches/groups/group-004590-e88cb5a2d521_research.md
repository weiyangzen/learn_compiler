## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/user_ringbuf.c`
- Purpose: selftest driver for libbpf user ring buffer semantics and kernel consumption paths, covering mapping protections, malformed posts, basic reserve/submit/discard flow, message protocol round-trips, and blocking reserve wakeups.
- Important symbols/config: `c_sample_size`, `c_ringbuf_size`, `c_max_entries` size the maps; `open_load_ringbuf_skel()` overrides `user_ringbuf` and `kernel_ringbuf` max entries before load; `load_skel_create_ringbufs()` wires skeleton BSS filtering (`pid`) plus libbpf `ring_buffer`/`user_ring_buffer` objects.
- Dependencies/integration: relies on `user_ringbuf_success` and `user_ringbuf_fail` skeletons plus `test_user_ringbuf.h` message/sample ABI; uses syscalls like `getpgid`, `prctl`, `prlimit64` only as triggers to make attached BPF programs drain or process buffers.
- Risks/study notes: several tests directly `mmap()` ringbuf pages and manually publish headers/prod positions, so they are exercising ABI details like `BPF_RINGBUF_HDR_SZ`, 8-byte alignment, and release/acquire ordering; `test_user_ringbuf_msg_protocol()` batches validation every 8 messages; blocking reserve depends on async kernel wakeup via a helper thread.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/varlen.c`
- Purpose: validates variable-length payload copying/reporting done by the paired BPF program, including BSS-backed and data-backed payload outputs and a bad-read path.
- Important symbols/config: `CHECK_VAL` wraps numeric assertions; the test seeds `bss->buf_in1/2`, toggles `bss->capture`, and verifies `payload{1..4}_len{1,2}`, `total{1..4}`, and payload byte layout against `"Hello, \0World!\0"`.
- Dependencies/integration: depends entirely on `test_varlen.skel.h` exposing BSS/data sections with fixed field names; trigger mechanism is just writing shared memory and sleeping briefly.
- Risks/study notes: the test assumes the BPF side will react within `usleep(1)` and that payload buffers preserve embedded NULs; `payload_bad` checks specifically encode partial-copy/`-EFAULT` behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verif_stats.c`
- Purpose: sanity check that verifier statistics are surfaced through `bpf_prog_info.verified_insns`.
- Important symbols/config: loads `trace_vprintk.lskel`, then calls `bpf_prog_get_info_by_fd()` on `skel->progs.sys_enter.prog_fd` and asserts `info.verified_insns > 0`.
- Dependencies/integration: uses the lightweight skeleton form (`.lskel.h`) and libbpf prog-info API only.
- Risks/study notes: minimal harness; failure usually means either load failed or kernel no longer populates verifier stats for loaded programs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier.c`
- Purpose: central dispatcher for a large verifier selftest suite, mostly by loading many generated skeleton byte blobs under reduced capabilities.
- Important symbols/config: `run_tests_aux()` drops `CAP_SYS_ADMIN`, installs an optional `pre_execution_cb`, then runs `test_loader__run_subtests`; `RUN(skel)` maps a skeleton name to its `__elf_bytes` factory; `init_test_val_map()` and its wrappers prepopulate maps for select tests.
- Dependencies/integration: depends on dozens of generated `verifier_*.skel.h` headers, `cap_helpers.h`, and `test_loader` infrastructure from `test_progs.h`; some tests use `RUN_TESTS(...)` instead of `RUN(...)`, implying skeleton-defined subtest metadata.
- Risks/study notes: this file is infrastructure-heavy, not verifier logic itself; the most important custom behavior is capability dropping and targeted map initialization for `verifier_array_access` and `verifier_value_ptr_arith`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier_kfunc_prog_types.c`
- Purpose: tiny wrapper to execute the skeleton-defined verifier kfunc/program-type subtests.
- Important symbols/config: `RUN_TESTS(verifier_kfunc_prog_types)` is the entire body.
- Dependencies/integration: delegates all real coverage to `verifier_kfunc_prog_types.skel.h` and the generic selftest macro framework.
- Risks/study notes: this file carries no custom setup; any interesting behavior lives in the BPF-side test definitions.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verifier_log.c`
- Purpose: exhaustive verifier-log behavior test for both program load and BTF load paths, especially fixed vs rolling logs, truncation, and `log_true_size`.
- Important symbols/config: `logs` places guard buffers around `buf`; `verif_log_subtest()` loads one skeleton program, captures a reference verifier log, then iterates every smaller buffer size in rolling and fixed modes; `verif_btf_log_subtest()` mirrors the same logic for `bpf_btf_load()`.
- Dependencies/integration: uses libbpf `bpf_prog_load_opts`, `bpf_btf_load_opts`, dynamic in-memory BTF creation via `libbpf/btf.h`, and `test_log_buf.skel.h` to supply good/bad programs.
- Risks/study notes: the test is intentionally ABI-sensitive around `-ENOSPC`, NUL termination, untouched tail bytes, and equality of fixed/rolling `log_true_size`; it also mutates a raw `btf_type.size` to fabricate invalid BTF.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/verify_pkcs7_sig.c`
- Purpose: end-to-end tests for PKCS#7 signature verification kfunc usage from BPF, covering map-fed data/signatures and fsverity+xattr enforcement.
- Important symbols/config: `struct data` is the map ABI; `libbpf_print_cb()` detects missing `bpf_verify_pkcs7_signature` support; helper routines shell out to `verify_sig_setup.sh` and `sign-file`, parse module signatures, and manipulate keyrings/xattrs.
- Dependencies/integration: depends on two skeletons (`test_verify_pkcs7_sig`, `test_sig_in_xattr`), Linux keyring syscalls, fsverity support, module signature format (`struct module_signature`), and external helper binaries/scripts in the selftests tree.
- Risks/study notes: environment-sensitive and feature-gated; many branches intentionally tolerate unavailable modules or fsverity support by skipping; correctness hinges on BSS-controlled keyring IDs, signature sizes, and monitored PID filtering.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vmlinux.c`
- Purpose: validates that multiple attachment styles against vmlinux/BTF-described kernel targets all fire correctly.
- Important symbols/config: `setup_hrtimer_progs()` prefers `hrtimer_start_range_ns_user` if present in BTF, retargets the fentry program, and disables autoattach for a bare `kprobe`; `nsleep()` triggers the hrtimer path.
- Dependencies/integration: uses `test_vmlinux.skel.h`, `libbpf_find_vmlinux_btf_id()`, manual `bpf_program__attach_kprobe()`, and BSS booleans set by the BPF side.
- Risks/study notes: attachment target selection is kernel-version-sensitive; successful test requires tracepoint, raw tracepoint, tp_btf, kprobe, and fentry all updating shared BSS flags.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/vrf_socket_lookup.c`
- Purpose: namespace/VRF topology test intended to prove TC/XDP socket lookup helpers are VRF-aware.
- Important symbols/config: `setup()` creates two namespaces, two veth pairs, and a VRF in `NS0`; `attach_progs()` installs TC ingress and XDP programs from `vrf_socket_lookup.skel`; `_test_vrf_socket_lookup()` opens bound servers inside/outside VRF and checks `skel->bss->lookup_status`.
- Dependencies/integration: heavily uses `network_helpers.h` for namespace switching, servers, timeouts, and sockaddr setup; BPF side exposes `tc_socket_lookup` and `xdp_socket_lookup`.
- Risks/study notes: visible subtest calls look suspicious: every invocation passes `SOCK_STREAM, false, false`, even for UDP and `tcp_skc` variants, so this C harness appears to miss intended protocol/mode variation unless the snippet is outdated or the skeleton ignores those fields.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wakeup_source.c`
- Purpose: tests wakeup-source iteration kfunc support and verifier rejection cases.
- Important symbols/config: `lock_ws()`/`unlock_ws()` manipulate `/sys/power/wake_lock`; `process_sample()` scans ringbuf samples for a named wakeup source and records active/total time; main test first checks vmlinux BTF for `bpf_wakeup_sources_get_head`.
- Dependencies/integration: depends on `test_wakeup_source.skel.h`, `wakeup_source_fail.skel.h`, and the ABI from `progs/wakeup_source.h` (`struct wakeup_event_t`).
- Risks/study notes: environment-sensitive because `/sys/power/wake_lock` and the kfunc must exist; the actual iteration is driven by `bpf_prog_test_run_opts()` on the BPF program, then drained via libbpf ring buffer.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wq.c`
- Purpose: exercises BPF workqueue support, both success/failure suites and a custom “map without BTF” verifier rejection.
- Important symbols/config: `serial_test_wq()` reruns a success case, attaches `wq` skeleton, invokes `test_syscall_array_sleepable`, waits briefly, then checks `bss->ok_sleepable`; `test_failure_map_no_btf()` reuses a plain ARRAY map FD for a skeleton map and expects a verifier log substring.
- Dependencies/integration: uses `wq.skel.h`, `wq_failures.skel.h`, program test-run APIs, verifier logs, and `bpf_map__reuse_fd()` to swap map backing.
- Risks/study notes: custom failure test is specifically about BTF availability for maps used with `bpf_wq`; the timer/workqueue success check is timing-sensitive but intentionally given extra slack.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp.c`
- Purpose: packet-level smoke test for the classic XDP IP tunnel sample object.
- Important symbols/config: loads `./test_xdp.bpf.o`, seeds the `vip2tnl` map with IPv4/IPv6 tunnel entries, test-runs against `pkt_v4` and `pkt_v6`, and inspects rewritten protocol fields in the returned buffer.
- Dependencies/integration: relies on packet fixtures and helper types from `network_helpers.h` / test headers (`struct vip`, `struct iptnl_info`, `pkt_v4`, `pkt_v6`).
- Risks/study notes: no skeleton is used here; it validates observable packet rewrite results (`XDP_TX`, output sizes, encapsulation protocol headers) rather than internal state.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_frags.c`
- Purpose: validates an XDP program that mutates data spanning linear and fragmented packet regions during `bpf_prog_test_run`.
- Important symbols/config: hand-built buffers store an offset in the first word and marker bytes at target positions; repeated runs cover head-only, frag-only, head-to-frag, frag-to-frag, and oversized-buffer cases.
- Dependencies/integration: directly opens `test_xdp_update_frags.bpf.o`, grabs the first program, and uses `bpf_prog_test_run_opts()` without any live interface.
- Risks/study notes: assumptions about linear area size and `max_skb_frags` come from `/proc/sys/net/core/max_skb_frags` and kernel test-run implementation; last check intentionally expects `-ENOMEM` for unsupported synthetic frame sizes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_adjust_tail.c`
- Purpose: broad coverage for XDP tail grow/shrink behavior on linear and fragmented packets, including architecture/page-size-specific limits.
- Important symbols/config: separate helpers test shrink, grow, maximal grow, fragmented shrink, and fragmented grow; page size gates 4K vs 64K scenarios; `test_xdp_adjust_tail_grow2()` inspects zero-filled grown regions and `ENOSPC` behavior from limited output copy size.
- Dependencies/integration: uses `test_xdp_adjust_tail_{shrink,grow}.bpf.o`, `pkt_v4`, `pkt_v6`, and raw buffers passed through `bpf_prog_test_run_opts()`.
- Risks/study notes: many assertions encode kernel memory-layout expectations (`XDP_PACKET_HEADROOM`, skb tailroom, page-size-dependent fragmentation), so this is a regression test for subtle XDP buffer management semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_attach.c`
- Purpose: tests attach/replace/detach semantics for XDP programs, including `old_prog_fd` checks and error-message reporting from failed link creation.
- Important symbols/config: `test_xdp_attach()` loads three copies of the same XDP object, tracks their program IDs, and verifies guarded replacement/removal on loopback; `test_xdp_attach_fail()` uses a tracing skeleton plus perf buffer to capture a kernel-emitted error string after invalid `bpf_link_create()` flags.
- Dependencies/integration: depends on `test_xdp_attach_fail.skel.h`, perf-buffer plumbing, and standard XDP attach/query libbpf APIs.
- Risks/study notes: the first half validates race-prevention semantics around `old_prog_fd`; the failure-path test asserts on a string prefix, so wording changes in kernel trace output could break it.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bonding.c`
- Purpose: extensive functional and regression coverage for XDP on bonding devices: master/slave attach rules, distribution behavior, feature propagation, redirect corner cases, nested bonds, and xmit-policy compatibility.
- Important symbols/config: `struct skeletons` caches three loaded skeletons and active links; `bonding_setup()` builds bonded veth topologies and conditionally attaches dummy/XDP_TX programs; multiple focused helpers test packet distribution, redirect-multi devmap behavior, attach rejection rules, feature queries, and a no-`UP` round-robin redirect crash regression.
- Dependencies/integration: relies on network namespace control, raw AF_PACKET traffic generation, `xdp_dummy`, `xdp_tx`, and `xdp_redirect_multi_kern` skeletons, plus bond driver mode/xmit policy enums from kernel headers.
- Risks/study notes: this is highly environment-sensitive and stateful; many checks assume veth/bond feature flags, rx counters from `/proc/net/dev`, and successful restoration of the root netns. It is also a good map of kernel/user ABI around bond XDP constraints.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bpf2bpf.c`
- Purpose: verifies XDP program introspection using fentry/fexit and `bpf_xdp_output()` perf samples across different packet sizes, including multi-buffer payloads.
- Important symbols/config: `on_sample()` validates metadata (`ifindex`, `pkt_len`) and payload bytes; `run_xdp_bpf2bpf_pkt_size()` test-runs the target XDP program with chosen packet lengths and checks perf output plus fentry/fexit BSS results.
- Dependencies/integration: loads `test_xdp.skel` for the target XDP program and `test_xdp_bpf2bpf.skel` for tracing, using `bpf_program__set_attach_target()` instead of `attach_prog_fd`.
- Risks/study notes: packet-size coverage spans 54B-equivalent, 1K, 4100, and 8200, so it intentionally hits multi-buffer cases; correctness depends on loopback ifindex and stable perf event ordering.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_context_test_run.c`
- Purpose: validates `bpf_prog_test_run` context rules for XDP and then exercises metadata/dynptr semantics on live veth and tuntap ingress paths.
- Important symbols/config: `test_xdp_context_error()` centralizes invalid-context assertions; `test_xdp_context_test_run()` checks `xdp_md` structural constraints (`data_meta`, queue indices, egress, max metadata length); later helpers build veth/tap/dummy setups and attach XDP+TC programs from `test_xdp_meta.skel`.
- Dependencies/integration: uses `test_xdp_context_test_run.skel.h`, `test_xdp_meta.skel.h`, namespace helpers, tuntap helpers, TC attach APIs, and `bpf_prog_stream_read()` for dumping error output from stream-enabled BPF programs.
- Risks/study notes: this file mixes pure API validation with live-packet integration testing; the mirrored tuntap tests are especially useful for studying metadata survival across clone/mirred and helper-induced headroom changes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_cpumap_attach.c`
- Purpose: tests CPUMAP entry programs: attaching allowed program types, rejecting invalid FDs/program types, and enforcing frags/non-frags compatibility.
- Important symbols/config: `test_xdp_with_cpumap_helpers()` attaches a redirecting XDP program to loopback in SKB mode, inserts a `BPF_XDP_CPUMAP` program into `cpu_map`, verifies stored `prog_id`, triggers redirect, and exercises negative updates; `test_xdp_with_cpumap_frags_helpers()` mirrors the positive path for frags programs.
- Dependencies/integration: depends on `test_xdp_with_cpumap_helpers.skel.h` and `...frags_helpers.skel.h`, plus namespace setup to bring loopback up.
- Risks/study notes: checks are specifically about map-entry ABI and kernel validation, not packet contents; the mixed frags/non-frags rejection is an important compatibility rule surfaced directly here.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_dev_bound_only.c`
- Purpose: regression test for device-bound-only XDP program loading versus offload-device handling.
- Important symbols/config: `load_dummy_prog()` builds a 2-insn XDP program and passes `prog_ifindex` plus optional `BPF_F_XDP_DEV_BOUND_ONLY`; the test loads one dev-bound-only program on a veth, then expects a plain device-bound load without the flag to fail with `-EINVAL`.
- Dependencies/integration: only uses raw libbpf program load APIs and a temporary netns/veth.
- Risks/study notes: the whole point is preventing a kernel NULL dereference in offload bookkeeping when a non-offload device receives a program with `prog_ifindex`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_devmap_attach.c`
- Purpose: parallel to CPUMAP tests, but for DEVMAP entry programs and devmap-specific verifier constraints.
- Important symbols/config: `test_xdp_with_devmap_helpers()` inserts a `BPF_XDP_DEVMAP` program into a devmap entry, verifies `prog_id`, triggers live redirect, and rejects wrong program types/frags mixing; `test_neg_xdp_devmap_helpers()` expects load failure when egress ifindex is accessed without attach type; `test_xdp_devmap_tailcall()` checks attach-type combinations for tailcalls.
- Dependencies/integration: uses three skeletons: normal helpers, tailcall verifier cases, and frags helpers; `test_xdp_with_devmap_helpers_veth()` exercises the same path on a real veth pair instead of loopback.
- Risks/study notes: this file captures both runtime map-entry semantics and verifier-time attach-type discipline; frags compatibility is again explicitly enforced in both directions.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_do_redirect.c`
- Purpose: tests live-frame XDP redirect/TX/PASS behavior, max test-run packet sizes, and namespace-based redirect-by-ifindex connectivity.
- Important symbols/config: `test_xdp_do_redirect()` builds a veth pair in a netns, enables IPv6 forwarding and GRO, attaches counting XDP/TC programs from `test_xdp_do_redirect.skel`, runs a redirecting XDP program `NUM_PKTS` times with live frames and metadata, then checks BSS packet counters; `test_max_pkt_size()` probes allowed synthetic frame size limits.
- Dependencies/integration: relies on `test_xdp_do_redirect.skel.h`, `xdp_dummy.skel.h`, XDP feature queries, TC attach helpers, and namespace helpers.
- Risks/study notes: the first scenario is a deadlock regression test around live-frame redirect on the same CPU; the later `test_xdp_index_redirect()` path builds three namespaces and validates simple ping forwarding using XDP ifindex redirects.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_flowtable.c`
- Purpose: validates `bpf_xdp_flow_lookup` behavior against nftables flowtables in a routed veth/dummy topology.
- Important symbols/config: creates TX/RX namespaces plus forwarding dummy/veth devices, configures nft flowtable and forwarding rules for UDP port `12345`, attaches `xdp_flowtable_do_lookup`, sends `N_PACKETS` UDP packets, and checks a `stats` map counter.
- Dependencies/integration: depends on `nft` tool availability, `xdp_flowtable.skel.h`, namespace helpers, and a simple map ABI (`stats[0]`).
- Risks/study notes: very environment-sensitive because nftables and forwarding must work; the assertion allows a small miss (`>= N_PACKETS - 2`), acknowledging timing/flow establishment variance.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_info.c`
- Purpose: queries XDP attachment IDs and feature flags on loopback before and after attaching a dummy XDP program.
- Important symbols/config: checks `bpf_xdp_query_id()` for none/SKB/DRV modes, loads `xdp_dummy.bpf.o`, attaches in SKB mode, rechecks returned program IDs, and asserts `bpf_xdp_query()` reports zero driver-mode features on loopback.
- Dependencies/integration: uses plain object loading and XDP query APIs only.
- Risks/study notes: mostly ABI smoke coverage; assumes loopback is ifindex 1 and that driver-mode queries on `lo` succeed but return no features.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_link.c`
- Purpose: covers interaction between legacy XDP attachment and BPF link-based XDP attachment/update/detach semantics.
- Important symbols/config: loads two identical skeletons to get distinct program IDs, first attaches via `bpf_xdp_attach()`, then verifies link attach is blocked; after detach, attaches via `bpf_program__attach_xdp()`, validates replacement blocking, uses `bpf_link__update_program()`, and inspects `bpf_link_info`.
- Dependencies/integration: depends on `test_xdp_link.skel.h` and standard prog/link info APIs.
- Risks/study notes: key study point is exclusivity between legacy attach and links, and that detached link info retains `prog_id` but zeroes the bound ifindex.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_metadata.c`
- Purpose: full-stack test of XDP metadata capture and AF_XDP metadata exchange, including timestamps, hash/VLAN info, TX checksum/timestamp offload, dev-bound program restrictions, devmap/progmap restrictions, and freplace on a device-bound program.
- Important symbols/config: `struct xsk` wraps AF_XDP rings; `open_xsk()`, `generate_packet()`, `complete_tx()`, and `verify_xsk_metadata()` implement the user-space AF_XDP side; the main test sets up TX/RX namespaces, veth+VLAN, attaches dev-bound XDP programs, populates an XSKMAP, validates metadata for AF_XDP-originated and inet-originated traffic, then loads `xdp_metadata2` freplace.
- Dependencies/integration: uses `xdp_metadata.skel.h`, `xdp_metadata2.skel.h`, `xsk.h`, AF_XDP/libxdp APIs, network helpers, and kernel metadata ABI in `xdp_metadata.h`.
- Risks/study notes: this is one of the denser integration tests in the set; it mixes device-bound verifier rules with live XSK data-path behavior. Several assertions depend on exact checksum, VLAN TCI/proto, and presence/absence of RSS hash metadata depending on packet source.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_noinline.c`
- Purpose: validates a noinline XDP load-balancer sample across IPv4/IPv6 and checks per-CPU stats aggregation.
- Important symbols/config: seeds `vip_map`, `ch_rings`, and `reals`, runs `balancer_ingress_v4` and `_v6`, checks returned magic value in the rewritten packet, then sums per-CPU `stats` entries and compares against `MAGIC_BYTES * NUM_ITER * 2`.
- Dependencies/integration: depends on `test_xdp_noinline.skel.h`, packet fixtures, and constants like `VIP_NUM`, `MAGIC_VAL`, `NUM_ITER` from included test headers.
- Risks/study notes: good example of data-path plus map-state verification; per-CPU stats aggregation is the main integration check beyond packet rewrite.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_perf.c`
- Purpose: simple throughput-oriented test-run benchmark for a dummy XDP program.
- Important symbols/config: loads `xdp_dummy.bpf.o`, runs it 1,000,000 times over 128-byte buffers via `bpf_prog_test_run_opts()`, and asserts pass-through behavior.
- Dependencies/integration: uses only standard test-run/object-load APIs.
- Risks/study notes: there is no explicit timing assertion in the visible code; it is more a stress/smoke run than a pass/fail performance threshold.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_pull_data.c`
- Purpose: validates `bpf_xdp_pull_data()` behavior for linear and multi-buffer packets under varied headroom/tailroom conditions.
- Important symbols/config: `find_xdp_sizes()` infers effective `xdp_frame` and `skb_shared_info` occupancy by running a helper program; `run_test()` synthesizes buffers with marker bytes around offset 1024 and computes special maximal pull lengths using `PULL_MAX`/`PULL_PLUS_ONE`.
- Dependencies/integration: relies on `test_xdp_pull_data.skel.h` exposing BSS fields `xdpf_sz`, `sinfo_sz`, `data_len`, and `pull_len`.
- Risks/study notes: strongly tied to kernel test-run XDP buffer layout; the test is careful to validate unchanged bytes around `data_end` after pulling and encode failure cases where no linear space remains.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_synproxy.c`
- Purpose: functional test for the `xdp_synproxy` userspace controller and associated XDP/TC synproxy behavior inside a namespace.
- Important symbols/config: `test_synproxy()` sets up a veth pair and iptables SYNPROXY rules, disables TX checksum offload, runs the `xdp_synproxy` CLI in XDP or TC mode, establishes a TCP connection, then reruns the CLI to verify the generated SYNACK count increments from 0 to 1.
- Dependencies/integration: depends on external binaries/scripts (`xdp_synproxy`, `xdp_dummy.bpf.o`), iptables-legacy, ethtool, and namespace helpers; TC mode also scrapes the attached TC filter output to extract a program ID.
- Risks/study notes: heavily environment-dependent; the escaping/comparison helpers exist because command output is part of the test oracle. It is an integration test for the whole synproxy stack, not just a BPF object.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_vlan.c`
- Purpose: validates VLAN tag manipulation by XDP plus TC in a two-namespace veth topology.
- Important symbols/config: `setup_network()` creates per-thread netns names, disables RX/TX VLAN offload on both ends, configures NS2 with a VLAN subinterface, and confirms ping initially fails; `xdp_vlan()` attaches an XDP program on NS1 ingress and a TC egress program to restore/push tags, then confirms bidirectional reachability.
- Dependencies/integration: uses `test_xdp_vlan.skel.h`, namespace helpers, XDP attach APIs, and TC clsact APIs.
- Risks/study notes: offload disabling is essential because the test requires the VLAN header to remain in packet payload. Two variants are covered: changing VLAN ID to 0 and fully removing the outer VLAN header.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdpwall.c`
- Purpose: load-only smoke test for `xdpwall` object compatibility with a specific LLVM codegen fix.
- Important symbols/config: just `xdpwall__open_and_load()` plus an assertion message mentioning the required LLVM commit.
- Dependencies/integration: depends on `xdpwall.skel.h`.
- Risks/study notes: no runtime behavior is exercised; failure here is mainly toolchain/load compatibility.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xfrm_info.c`
- Purpose: tests TC BPF interaction with XFRM interface metadata (`if_id`) across a three-namespace IPsec tunnel topology.
- Important symbols/config: `config_underlay()` creates NS0/NS1/NS2 veth underlay; `setup_xfrm_tunnel*()` installs xfrm states/policies with distinct `if_id`s; `setup_xfrmi_external_dev()` creates an external-mode `ipsec0` via raw netlink; `_test_xfrm_info()` attaches ingress/egress TC programs to `ipsec0` and verifies that ping responses carry the requested `if_id`.
- Dependencies/integration: depends on `xfrm_info.skel.h`, raw rtnetlink message building, TC attach APIs, and shell `ip xfrm` configuration.
- Risks/study notes: useful for studying external xfrmi configuration without relying on newer `iproute2` syntax; this is topology-heavy and sensitive to kernel XFRM support.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xsk.c`
- Purpose: harness for AF_XDP tests over a veth pair, parameterized by SKB or DRV mode and individual test specs from `test_xsk.h`.
- Important symbols/config: `setup_veth()` creates multi-queue veths and optionally enables busy-poll-related sysfs knobs; `configure_ifobj()` fills ifindices/shared-UMEM flags; `test_xsk()` derives hardware ring sizes, cacheline-aware UMEM tailroom, initializes TX/RX `ifobject`s, generates default packet streams, and dispatches `test_func`.
- Dependencies/integration: built around helper types/functions from `test_xsk.h`, `network_helpers.h`, and `xsk_xdp_progs.skel.h`.
- Risks/study notes: this file is framework glue, not a single test case. The notable configuration detail is computing `umem_tailroom` from `MAX_SKB_FRAGS_PATH` and cache line size to match kernel skb shared-info layout.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/access_map_in_map.c`
- Purpose: BPF-side regression program for concurrent access/replacement of inner maps inside map-in-map containers.
- Important symbols/config: defines one reusable `inner_map`, then both `outer_array_map` and `outer_htab_map` with that inner map preseeded in `.values`; `tgid` gates execution; `acc_map_in_map()` looks up a nonexistent key, then key 0, and repeatedly updates the inner map.
- Dependencies/integration: exposed through four attach points: kprobe and sleepable fentry variants for both array-of-maps and hash-of-maps; uses `SYS_PREFIX "sys_getpgid"` as the trigger.
- Risks/study notes: the loop is intended to keep touching the “old” inner map while userspace replaces it, so the interesting behavior is lifetime/safety under map replacement, not the stored value itself.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_atomics.c`
- Purpose: large BPF-side coverage program for arena-backed globals and arena page memory under atomic operations, including memory-ordering instructions and UAF recovery behavior.
- Important symbols/config: defines an mmapable `BPF_MAP_TYPE_ARENA` with architecture-specific `map_extra`; `skip_all_tests` / `skip_lacq_srel_tests` are compile/arch feature gates; multiple programs (`add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, `xchg`, `uaf`, `load_acquire`, `store_release`) operate on `__arena_global` variables or allocated pages.
- Dependencies/integration: depends on compiler feature macros, `bpf_arena_common.h`, inline raw BPF instruction emission via `BPF_ATOMIC_OP`, and tracing/syscall/raw tracepoint attach types.
- Risks/study notes: this file is very ABI- and architecture-sensitive. The `uaf` program intentionally performs atomics on freed arena pages for non-arm64/non-x86 targets to verify kernel recovery, while `load_acquire`/`store_release` only compile into real tests on supported arches/toolchains.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_htab.c`
- Purpose: BPF-side test of an arena-backed hash table implementation with both normal updates and replacement updates inside bounded loops.
- Important symbols/config: defines an mmapable arena, includes `bpf_arena_htab.h`, exports `htab_for_user`, `skip`, `zero`, large `arr1`, and `arr2`; `arena_htab_llvm()` allocates an arena hash table, initializes it, inserts up to 100000 elements, then updates the first 1000 again.
- Dependencies/integration: relies on arena experimental helpers/macros like `bpf_alloc`, `cast_kern`, `cast_user`, `can_loop`, and the included arena hash table implementation.
- Risks/study notes: the arrays are used partly to drive verifier bounded-loop reasoning; the exported `htab_for_user` suggests userspace later mmaps/inspects the arena structure directly.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_htab_asm.c`
- Purpose: alternate build of the same arena hash-table logic, forcing the assembly implementation path.
- Important symbols/config: `#define BPF_ARENA_FORCE_ASM` and `#define arena_htab_llvm arena_htab_asm` before including `arena_htab.c`.
- Dependencies/integration: fully reuses `arena_htab.c`.
- Risks/study notes: this is a compile-time variant, useful to compare LLVM-emitted versus forced-ASM arena handling with identical test logic.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_list.c`
- Purpose: arena-backed intrusive list test covering add/delete flows, sum accumulation, and optional non-sleepable execution under RCU read lock.
- Important symbols/config: defines an arena plus included alloc/list helpers; `struct elem` embeds `arena_list_node`; globals include `list_head`, `list_sum`, `cnt`, `skip`, `nonsleepable`, `arena_sum`, `test_val`, and `global_head`; `arena_list_add()` allocates and prepends `cnt` elements, `arena_list_del()` iterates, sums, deletes, and frees.
- Dependencies/integration: depends on `bpf_arena_alloc.h`, `bpf_arena_list.h`, experimental arena address-space support, and `bpf_rcu_read_lock/unlock` ksyms.
- Risks/study notes: `nonsleepable` deliberately toggles an RCU-locked path to test list operations in non-sleepable context; `skip` is set when arena address-space casting is unavailable.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_spin_lock.c`
- Purpose: tests an arena-resident spin lock with IRQ-save semantics from a TC program.
- Important symbols/config: mmapable arena with arch-specific `map_extra`; globals `cs_count`, `lock`, `test_skip`, `counter`, `limit`; `prog()` acquires `arena_spin_lock_irqsave`, conditionally increments `counter`, executes `bpf_repeat(cs_count)`, and unlocks.
- Dependencies/integration: relies on `bpf_arena_spin_lock.h`, atomic/address-space feature macros, and a TC attach type.
- Risks/study notes: `test_skip` encodes why a test was skipped or unsupported (`1`, `2`, `3` meanings are implied by code path); error `-EOPNOTSUPP` is handled explicitly as a capability probe.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_strsearch.c`
- Purpose: self-contained arena-backed glob-matching test suite executed inside BPF.
- Important symbols/config: stores all test vectors in a single `__arena` string blob `glob_tests`; `test()` wraps `glob_match`; `arena_strsearch()` walks the encoded test list, counts successes, and returns `-1` if any case failed.
- Dependencies/integration: depends on `bpf_experimental.h` and the included `bpf_arena_strsearch.h` implementation, plus helper `bpf_arena_strlen()`.
- Risks/study notes: notable design choice is packing pattern/string pairs into one arena string to force section placement; the loop uses `cond_break`/bounded-loop infrastructure rather than dynamic parsing with arbitrary lengths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/async_stack_depth.c`
- Purpose: verifier-negative test for combined stack-depth accounting across async callbacks and pseudo-calls.
- Important symbols/config: hash map `hmap` stores `struct hmap_elem { struct bpf_timer timer; }`; `timer_cb()` uses a 256-byte stack frame; `bad_timer_cb()` uses a 300-byte frame and calls `timer_cb()`; two TC programs are annotated `__failure __msg("combined stack size of 2 calls is")`.
- Dependencies/integration: uses `bpf_timer_set_callback()` as the async-call root and `bpf_misc.h` verifier expectation annotations.
- Risks/study notes: this file is purely verifier-oriented; the stack sizes are intentionally tuned to exceed limits when combined through callback registration or explicit call chains.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/atomic_bounds.c`
- Purpose: verifier/optimization test that atomic fetch-add results preserve enough constant knowledge for dead-loop elimination/bounds reasoning.
- Important symbols/config: feature-gated `skip_tests`; `sub` fentry program performs `b = __sync_fetch_and_add(&a, 1)` with `a` initialized to 0, then loops `while (b)` even though `b` should be known-zero.
- Dependencies/integration: attaches to `bpf_fentry_test1` and uses the `BPF_PROG` macro from `bpf_tracing.h`.
- Risks/study notes: the core study question is in the comment: whether the verifier can deduce `b == 0` after the atomic operation.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/atomics.c`
- Purpose: baseline non-arena atomic-operation coverage program for global and stack variables.
- Important symbols/config: feature-gated `skip_tests`, PID filter, and separate raw tracepoint programs for `add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, and `xchg`; each records both mutated values and fetched return values in globals.
- Dependencies/integration: simpler sibling of `arena_atomics.c`, using standard globals rather than `__arena_global` storage and only GNU `__sync_*` builtins.
- Risks/study notes: good reference for expected semantics of each atomic builtin before adding arena/address-space complexity; all logic is dormant unless `ENABLE_ATOMICS_TESTS` is enabled.
