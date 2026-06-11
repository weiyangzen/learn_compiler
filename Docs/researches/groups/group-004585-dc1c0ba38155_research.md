## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_lookup.c`
- Purpose: end-to-end selftest for the `BPF_SK_LOOKUP` netns hook, covering attach/query semantics, socket redirection, lookup drops, helper behavior, reuseport interaction, and multi-program execution order.
- Important symbols/configuration: `struct test` parameterizes each scenario; `attach_lookup_prog()` binds programs to `/proc/self/ns/net`; `update_lookup_map()` populates the BPF socket map used by lookup programs; `switch_netns()` creates an isolated netns and configures loopback IPv6 addresses.
- Dependencies: heavy use of `network_helpers.h`, `test_progs.h`, libbpf APIs, `test_sk_lookup.skel.h`, and socket options like `SO_ATTACH_REUSEPORT_EBPF`, `SO_COOKIE`, `IP[V6]_RECVORIGDSTADDR`.
- Integration role: this is the userspace harness for a generated BPF skeleton, validating kernel lookup-path behavior with real TCP/UDP sockets and with `bpf_prog_test_run_opts()` for direct helper/context tests.
- Risks: behavior is highly timing/state dependent; correctness assumes helper routines preserve expected socket state, reuseport selection ordering, and IPv4-mapped IPv6 handling; failures can come from kernel networking or namespace setup rather than BPF logic alone.
- Study notes: the file splits nicely into attach/query tests, live redirect/drop tests, helper-specific `sk_assign` tests, and ordered multi-program tests; `run_lookup_prog()`, `drop_on_lookup()`, and `run_multi_prog_lookup()` are the key orchestration entry points.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_omem_uncharge.c`
- Purpose: regression test for socket local storage memory-accounting uncharge on socket destruction.
- Important symbols/configuration: opens `sk_storage_omem_uncharge` skeleton, updates `sk_storage` twice for one socket, attaches probes, then closes the socket and asserts `cookie_found == 2` and `omem == 0` in BSS.
- Dependencies: libbpf skeleton APIs, `SO_COOKIE`, `bpf_map_update_elem`, and `test_progs.h` assertion helpers.
- Integration role: validates that local-storage updates and later socket teardown do not leave outstanding memory charge.
- Risks: very narrow test surface; it assumes the attached BPF side records both updates and final omem state correctly, but the BPF implementation is not visible here.
- Study notes: the comment explicitly says no netns is needed because the socket is standalone and unbound, so the test isolates storage/accounting rather than networking.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_storage_tracing.c`
- Purpose: tests tracing programs that attach socket local storage and observe TCP lifecycle state transitions.
- Important symbols/configuration: `struct sk_stg` stores `pid`, `last_notclose_state`, and `comm`; `check_sk_stg()` validates map contents per socket; `do_test()` drives a loopback TCP connection through shutdown paths and checks expected TCP states.
- Dependencies: `test_sk_storage_tracing.skel.h`, `test_sk_storage_trace_itself.skel.h`, `network_helpers.h`, socket syscalls, and a BPF map keyed by socket FD.
- Integration role: proves tracing programs can populate per-socket storage for listen, active, and passive sockets and that self-tracing is rejected (`test_sk_storage_trace_itself__open_and_load()` must return `NULL`).
- Risks: state assertions rely on exact kernel TCP state progression (`BPF_TCP_FIN_WAIT2`, `BPF_TCP_LAST_ACK`), so kernel behavior changes could break expectations.
- Study notes: `del_sk_stg_map` is used as a control signal to trigger deletion behavior; the deliberate self-tracing load failure is an important verifier/attachment guardrail test.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_ctx.c`
- Purpose: validates `bpf_prog_test_run_opts()` handling of `struct __sk_buff` input/output context for `BPF_PROG_TYPE_SCHED_CLS`.
- Important symbols/configuration: initializes many writable/read-only-ish skb fields, intentionally sets invalid combinations (`ctx_size_* == 0`, non-zero `len`, `tc_index`, `hash`, `sk`) and then checks successful context mutation on valid input.
- Dependencies: `bpf_prog_test_load("./test_skb_ctx.bpf.o", ...)`, `pkt_v4` from `network_helpers.h`, and libbpf test-run APIs.
- Integration role: exercises kernel-side test-run validation rules for skb contexts and confirms that the BPF program can update expected fields in-place.
- Risks: depends on exact kernel validation policy for test-run skb contexts; changes to allowed/disallowed fields would change expected failures.
- Study notes: the final assertions make this a good reference for which skb fields are preserved vs. writable across test-run boundaries.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_helpers.c`
- Purpose: smoke test for skb helper behavior under `BPF_PROG_TYPE_SCHED_CLS`.
- Important symbols/configuration: only seeds `wire_len`, `gso_segs`, and `gso_size`, loads `./test_skb_helpers.bpf.o`, and runs it once.
- Dependencies: `pkt_v4`, `bpf_prog_test_load`, and `bpf_prog_test_run_opts`.
- Integration role: minimal harness ensuring the paired BPF object loads and executes against an skb-shaped context.
- Risks: assertions are shallow; it only checks load and test-run success, so semantic regressions inside the BPF program may go unnoticed unless that program self-validates.
- Study notes: unlike `skb_ctx.c`, this file delegates almost all checking to the BPF side.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skb_load_bytes.c`
- Purpose: tests `bpf_skb_load_bytes`-style offset validation via a skeleton-controlled BPF program.
- Important symbols/configuration: writes `skel->bss->load_offset`, runs `skb_process`, and checks `test_result` for invalid offset `-1` (`-EFAULT`) versus valid offset `10` (`0`).
- Dependencies: `skb_load_bytes.skel.h`, `pkt_v4`, test-run APIs, and a zeroed `__sk_buff` context.
- Integration role: tight userspace wrapper around a BPF program whose behavior is parameterized through BSS rather than separate programs.
- Risks: only two offsets are tested, so boundary coverage is limited.
- Study notes: this is a clean example of using skeleton BSS as a test control channel.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skc_to_unix_sock.c`
- Purpose: validates conversion/introspection of generic socket context into Unix-socket-specific information during a listen event.
- Important symbols/configuration: sets `rodata->my_pid`, attaches the skeleton, binds an abstract Unix socket at `@skc_to_unix_sock`, calls `listen()`, then checks `skel->bss->path`.
- Dependencies: `test_skc_to_unix_sock.skel.h`, `sockaddr_un`, `strscpy`, and standard AF_UNIX socket syscalls.
- Integration role: trigger harness for a BPF program that should observe `unix_listen` and copy the bound path out.
- Risks: relies on abstract namespace encoding (`sun_path[0] = '\0'`) and exact BPF-side path formatting.
- Study notes: the test distinguishes kernel-visible abstract socket names from ordinary filesystem paths.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/skeleton.c`
- Purpose: broad validation of libbpf-generated skeleton behavior, including mmap-backed sections, dynamic data sections, kconfig externs, read-mostly data, and embedded ELF bytes access.
- Important symbols/configuration: exercises `test_skeleton__open/load/attach/destroy`, reads `.bss`, `.data`, `.rodata`, `.data.dyn`, `.rodata.dyn`, `kconfig`, and `data_read_mostly`; checks `test_skeleton__elf_bytes()`.
- Dependencies: generated `test_skeleton.skel.h`, libbpf map metadata APIs, `mmap`, and a tracepoint-triggering `usleep(1)`.
- Integration role: canonical selftest for skeleton codegen/runtime semantics rather than any single BPF helper.
- Risks: dense test with many orthogonal checks; failures may indicate skeleton codegen, map flags, extern resolution, mmap behavior, or BPF logic.
- Study notes: this is one of the best reference files for how libbpf surfaces section-backed globals through skeleton structs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sleepable_tracepoints.c`
- Purpose: validates sleepable tracepoint/raw-tracepoint/tp_btf program attachment and test-run behavior, including rejection cases.
- Important symbols/configuration: `run_test()` triggers `getcwd` via raw syscall and checks BSS flags; separate helpers cover auto-attach, attach-only success, expected attach rejection, bare raw tracepoint/tracepoint APIs, and `bpf_prog_test_run_opts()`.
- Dependencies: `test_sleepable_tracepoints.skel.h`, `test_sleepable_tracepoints_fail.skel.h`, libbpf attach APIs, and `__NR_getcwd`.
- Integration role: confirms both supported attach surfaces and unsupported combinations for sleepable tracepoint programs.
- Risks: attachment semantics are kernel-version sensitive; the file mixes runtime-triggered tests with verifier/load rejection tests.
- Study notes: `test_run_on_cpu_reject` is notable because it asserts a specific flag combination is forbidden for these programs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/snprintf.c`
- Purpose: positive and negative coverage for BPF-side `bpf_snprintf` format parsing and output generation.
- Important symbols/configuration: expected outputs are compiled into macros; `test_snprintf_positive()` attaches a tracing skeleton and checks BSS buffers/return lengths; `load_single_snprintf()` loads a small one-format skeleton to test verifier acceptance/rejection of format strings.
- Dependencies: `test_snprintf.skel.h`, `test_snprintf_single.skel.h`, `usleep(1)`, and standard string/memory helpers.
- Integration role: splits runtime formatting verification from load-time format validation.
- Risks: some expectations intentionally avoid exact matching because kernel/compiler behavior is unstable (`%pB`, hashed `%p`); the negative tests depend on verifier-side format parser rules.
- Study notes: the 10-byte `fmt` copy in `load_single_snprintf()` is central to the negative cases and mirrors the comment about maximum format length.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/snprintf_btf.c`
- Purpose: verifies that `bpf_snprintf_btf` works on a real packet-path-triggered program and that all intended subtests execute.
- Important symbols/configuration: opens/loads/attaches `netif_receive_skb`, triggers traffic with `ping -c 1 127.0.0.1`, then checks `bss->ret`, `skip`, `ran_subtests`, and `num_subtests`.
- Dependencies: `netif_receive_skb.skel.h`, `linux/btf.h`, `system("ping ...")`, and standard selftest assertions.
- Integration role: live integration test for BTF-aware formatting in a trace/network hook context.
- Risks: depends on `ping` availability and on runtime kernel support for `__builtin_btf_type_id`; skip path is explicitly handled.
- Study notes: this file checks aggregate execution counters rather than formatting strings directly, so detailed correctness lives on the BPF side.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_addr.c`
- Purpose: large matrix test for cgroup `sock_addr` hooks across bind/connect/sendmsg/recvmsg/getsockname/getpeername, IPv4/IPv6/Unix, user syscalls, and synthetic kernel-call entrypoints.
- Important symbols/configuration: `struct sock_addr_test` fully describes each case; `struct sock_ops` abstracts user vs. kernel-backed operations; `BPF_SKEL_FUNCS`/`BPF_SKEL_FUNCS_RAW` macros generate loader/attacher pairs for many skeletons; `tests[]` is the core manifest.
- Dependencies: many generated skeleton headers, `sock_addr_kern.skel.h`, `network_helpers.h`, cgroup helpers, netns helpers, and libbpf attach/test-run APIs.
- Integration role: this is the top-level orchestrator for an entire family of cgroup address-rewrite programs, including verifier/load rejection and runtime address mutation checks.
- Risks: extremely broad surface area; failures can come from address construction, attach-type mismatch expectations, synthetic kernel syscall emulation, or netns/cgroup environment setup.
- Study notes: read `tests[]` first, then `test_bind`/`test_connect`/`test_xmsg`/`test_get*name`; `sock_addr_kern` provides fake-kernel entrypoints via `bpf_prog_test_run_opts()` instead of real kernel internals.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_create.c`
- Purpose: tests `BPF_CGROUP_INET_SOCK_CREATE` programs built from raw instruction arrays rather than ELF objects.
- Important symbols/configuration: `tests[]` embeds tiny BPF programs that set `priority`, `mark`, `bound_dev_if`, deny selected socket creations, or rely on compat mode without `expected_attach_type`; `load_prog()` counts instructions until `EXIT`.
- Dependencies: raw `struct bpf_insn` encoding macros from `<linux/bpf.h>`, libbpf `bpf_prog_load`, cgroup attachment, socket creation, and `getsockopt` verification.
- Integration role: low-level verifier/runtime coverage for cgroup sock-create hooks without skeleton generation.
- Risks: hard-coded raw instruction sequences are brittle and harder to maintain; one test labeled “AF_INET6” denial actually sets `.domain = AF_INET`, so intent and parameters should be checked carefully when studying failures.
- Study notes: this file is useful for understanding writable `struct bpf_sock` fields during socket creation and how attach type expectations are enforced at load time.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_destroy.c`
- Purpose: tests iterator-driven socket destruction for TCP/UDP client and server sockets.
- Important symbols/configuration: `start_iter_sockets()` attaches an iterator program and drains it; `test_tcp_client/server` and `test_udp_client/server` trigger traffic, run destruction iterators, and assert post-destroy syscall behavior and errno values.
- Dependencies: `sock_destroy_prog.skel.h`, `sock_destroy_prog_fail.skel.h`, `network_helpers.h`, cgroup attach for `sock_connect`, and netns setup with `ip netns`.
- Integration role: verifies that BPF iterators can identify and destroy target sockets and that resulting user-visible errors match expectations.
- Risks: errno expectations differ by protocol/state (`ECONNABORTED`, `ECONNRESET`, UDP override behavior), so these tests are sensitive to kernel socket teardown semantics.
- Study notes: the BPF side likely filters by `serv_port` from BSS for server destruction; the userspace harness explicitly seeds that field before iterator execution.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_fields.c`
- Purpose: validates reading many `bpf_sock` and `bpf_tcp_sock` fields from cgroup egress/ingress programs and updates to socket local storage with spin locks.
- Important symbols/configuration: `check_result()` inspects BSS snapshots of listen/server/client sockets and TCP stats; `init_sk_storage()` seeds two storage maps; `serial_test_sock_fields()` creates dedicated netns and parent/child cgroups and attaches three programs.
- Dependencies: `test_sock_fields.skel.h`, libbpf map APIs, cgroup helpers, `network_helpers.h`, netns creation via `unshare(CLONE_NEWNET)`, and IPv6 loopback TCP traffic.
- Integration role: integration test for socket field visibility, cgroup ID capture, and storage-map mutation from BPF networking hooks.
- Risks: many assertions rely on exact TCP accounting and state values after a controlled exchange; this can be noisy across kernel behavior changes.
- Study notes: the `linum_map` checks expose BPF-side failure locations indirectly, which is useful when a helper access fails inside the BPF program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_iter_batch.c`
- Purpose: stresses batched socket iterator resume logic when sockets are removed, added, destroyed, or when batches must be reallocated.
- Important symbols/configuration: `struct iter_out` and `struct sock_count` track iterator output by cookie; helpers like `remove_seen`, `remove_unseen`, `remove_all`, `add_some`, and `force_realloc` model different mid-iteration topology changes; `resume_tests[]` defines the scenario matrix.
- Dependencies: `sock_iter_batch.skel.h`, `network_helpers.h`, iterator attach/create APIs, reuseport server creation, optional child netns plus `tcp_child_ehash_entries` sysctl tuning, and socket cookies.
- Integration role: high-value regression test for iterator correctness under concurrent socket-set mutation for both listening and established sockets.
- Risks: complex state machine with many moving parts; correctness depends on bucket ordering, cookie tracking, and kernel hash table behavior, making it sensitive to implementation changes.
- Study notes: the file separates simple two-bucket batch reads in `do_test()` from much more realistic resume/mutation tests in `do_resume_test()`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_ops_get_sk.c`
- Purpose: regression test for `SOCK_OPS_GET_SK` / `SOCK_OPS_GET_FIELD` behavior in `BPF_CGROUP_SOCK_OPS`, specifically same-register and different-register cases.
- Important symbols/configuration: `run_sock_ops_test()` attaches one sockops program, triggers a TCP handshake, then subtests inspect BSS flags like `null_seen`, `bug_detected`, `field_null_seen`, and `diff_reg_bug_detected`.
- Dependencies: `sock_ops_get_sk.skel.h`, cgroup helpers, `network_helpers.h`, and TCP loopback connection setup.
- Integration role: narrow bug regression harness; BPF side detects whether helper/macros mishandle a `TCP_NEW_SYN_RECV` socket where `is_fullsock == 0`.
- Risks: only handshake-triggered path is tested; if the kernel state machine changes around `TCP_NEW_SYN_RECV`, expectations may need adjustment.
- Study notes: the source comment explicitly points to the paired BPF file for the bug description, so this C file is mainly the trigger/assert harness.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_post_bind.c`
- Purpose: tests `BPF_CGROUP_INET4/6_POST_BIND` programs using raw instruction arrays, including attach-type rejection, bind rejection, and bind retry behavior.
- Important symbols/configuration: `tests[]` encodes allow/deny policies by source IP/port; `bind_sock()` performs the actual bind and optional retry on a second port; `run_test()` loads raw programs, attaches them, and maps results to expected enums.
- Dependencies: raw BPF instruction macros, libbpf load/attach, `cgroup_helpers.h`, `netns_new/netns_free`, and standard bind/socket syscalls.
- Integration role: low-level coverage for post-bind policy enforcement and for verifying that rejection of one bind does not necessarily poison a later retry.
- Risks: raw instruction maintenance burden is high; result handling mixes attach failures and runtime `EPERM` paths, so debugging requires separating verifier, attach, and bind phases.
- Study notes: the retry cases are the most behaviorally interesting because they verify policy evaluation occurs per bind attempt, not per socket lifetime.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_cookie.c`
- Purpose: validates socket-cookie-based map updates across cgroup and tracing hooks.
- Important symbols/configuration: attaches three programs (`set_cookie`, `update_cookie_sockops`, `update_cookie_tracing`), creates a TCP6 connection, reads `socket_cookies` map by client FD, then checks `cookie_value == (local_port << 8) | 0xFF`.
- Dependencies: `socket_cookie_prog.skel.h`, cgroup helpers, `network_helpers.h`, `getsockname`, and map lookup by socket FD.
- Integration role: end-to-end test that BPF programs can derive, persist, and later update values keyed by socket identity/cookie.
- Risks: map content semantics are entirely BPF-defined, so only the final encoded value is visible from this file.
- Study notes: the expected value derives from the client’s assigned local port, not the server port, which is easy to miss.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_helpers.h`
- Purpose: shared helper layer for socket-centric selftests, providing fail-fast syscall wrappers, loopback address constructors, timeout polling, pair creation, and socket-kind introspection.
- Important symbols/configuration: macros like `xsocket`, `xbind`, `xsend`, `xbpf_*`-style failure reporting helpers; `init_addr_loopback*()` constructors; `create_pair()` and `create_socket_pairs()` abstract connected socket creation across AF_INET/AF_INET6/AF_UNIX/AF_VSOCK.
- Dependencies: standard socket APIs, `vm_sockets.h`, `error_at_line`, and selftest `CHECK_FAIL` plumbing assumed from including sources.
- Integration role: foundational utility header used by sockmap and other socket-heavy tests to reduce repetitive error handling and normalize timeouts.
- Risks: macro wrappers hide control flow and can make debugging stack traces less direct; some helpers preserve errno manually while others report immediately.
- Study notes: `take_fd()` plus `__close_fd` cleanup attributes emulate scoped resource management in C and are used heavily in pair-creation paths.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_basic.c`
- Purpose: large regression suite for `SOCKMAP`/`SOCKHASH`, covering map updates, iterator-based copying, program attach/query/link-update semantics, skb verdict behavior, peek/FIONREAD semantics, Unix/vsock corner cases, copied-seq recovery, and mixed native/BPF data flow.
- Important symbols/configuration: `connected_socket_v4()` creates a connected TCP socket using `TCP_REPAIR`; helpers like `test_sockmap_update`, `test_sockmap_copy`, `test_sockmap_skb_verdict_*`, `test_sockmap_zc`, `test_sockmap_copied_seq`, and `test_sockmap_multi_channels` each target a specific regression surface.
- Dependencies: many generated skeletons, `sockmap_helpers.h`, iterator APIs, epoll/ioctl/zerocopy/TCP repair/TCP zerocopy receive, Unix/vsock socket helpers, and both skb and sk_msg attachment types.
- Integration role: this is the central userspace harness for a wide range of sockmap/sockhash kernel features and historical regressions.
- Risks: broad kernel feature coverage means high flake potential and high coupling to exact socket-stack internals; some helper functions use subtle protocol-specific expectations, especially around `FIONREAD`, `copied_seq`, and zero-copy.
- Study notes: it helps to read subtests in groups: map lifecycle, attach/query/link semantics, skb-verdict data-path behavior, exotic socket families, then recovery/regression cases.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_helpers.h`
- Purpose: sockmap-specific helper header layered on top of `socket_helpers.h`.
- Important symbols/configuration: convenience wrappers `xbpf_map_*`, `xbpf_prog_attach/detach2`, pthread wrappers, and `add_to_sockmap()` for inserting two sockets at keys `0` and `1`.
- Dependencies: libbpf map/program APIs, pthreads, and failure-reporting macros from `socket_helpers.h`.
- Integration role: keeps sockmap tests terse and consistent, especially around BPF map/program operations that should abort the current test on failure.
- Risks: wrappers are macro-heavy and return raw syscall/libbpf results, so calling code still needs to handle semantics carefully.
- Study notes: `u32(v)`/`u64(v)` literal helpers are used to create temporary typed keys/values inline without local variables.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_ktls.c`
- Purpose: tests interactions between sockmap/sockhash and kTLS sockets, including forbidden updates, basic offload, sk_msg cork/push/pop behavior, and buffer-pressure cases.
- Important symbols/configuration: `init_ktls_pairs()` enables `TCP_ULP="tls"` and configures `TLS_TX/TLS_RX`; `test_sockmap_ktls_update_fails_when_sock_has_ulp()` checks sockmap update rejection after ULP install; `test_sockmap_ktls_tx_*` exercises BPF-controlled message transforms via BSS fields like `cork_byte`, `push_start/end`, and `pop_start/end`.
- Dependencies: `test_sockmap_ktls.skel.h`, `test_skmsg_load_helpers.skel.h`, `<linux/tls.h>`, `sockmap_helpers.h`, and working kTLS support in the kernel.
- Integration role: regression coverage for the contract between socket redirection/maps and TLS-offloaded TCP sockets, especially around protocol replacement and sk_msg processing.
- Risks: environment-sensitive because kTLS and TLS socket options must be supported; some formatting helpers `fmt_test_name()` appear to use constant expressions incorrectly for family/map string selection, so the label text may not reflect actual parameters.
- Study notes: distinguish the “update fails when sock has ULP” safety tests from the later data-path tests, which intentionally combine sockmap policy and TLS data movement on already connected pairs.
