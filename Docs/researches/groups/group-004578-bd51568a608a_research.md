## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/attach_probe.c`
- Purpose: broad attach-path regression suite for kprobe/kretprobe/uprobe/uretprobe behavior, covering manual attach APIs, auto-attach, name/address targeting, sleepable variants, ref_ctr handling, duplicate symbols, and long event names.
- Important symbols: `test_attach_probe_manual()`, `test_attach_kprobe_by_addr()`, `test_attach_probe_dup_sym()`, `test_attach_probe_auto()`, `test_uprobe_ref_ctr()`, `test_kprobe_sleepable()`, `test_uprobe_sleepable()`, and top-level `test_attach_probe()`. The `trigger_func*()` stubs are local uprobe targets. `uprobe_ref_ctr` in `.probes` emulates a USDT semaphore/refcount.
- Dependencies/config: relies on libbpf attach option structs (`bpf_kprobe_opts`, `bpf_uprobe_opts`, `bpf_test_run_opts`), selftest helpers like `get_uprobe_offset()`, `load_kallsyms()`, `ksym_get_addr()`, and multiple generated skeletons. Some coverage is gated by `__x86_64__`; duplicate-symbol tests assume `bpf_testmod` availability.
- Integration role: validates both skeleton-managed links and raw `bpf_program__attach_*` APIs, including error paths such as rejecting legacy address-based kprobes and failing sleepable kprobes. It also checks link cleanup by asserting `uprobe_ref_ctr == 0` after destroy.
- Risks/study notes: many assertions encode ABI expectations of libbpf/kernel attach semantics, so failures can indicate either API regressions or environment gaps. Long-name tests target event-name truncation/path handling. The `freplace` subtest specifically exercises forbidden replacement on a kprobe context-writing program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoattach.c`
- Purpose: verifies program-level auto-attach toggling works inside a skeleton.
- Important symbols: `test_autoattach()`, `bpf_program__set_autoattach()`, `bpf_program__autoattach()`, `test_autoattach__attach()`.
- Dependencies/config: uses `test_autoattach.skel.h` and expects two programs with observable `bss` flags `prog1_called` and `prog2_called`.
- Integration role: checks that disabling auto-attach on `prog2` before skeleton attach suppresses execution while `prog1` still auto-attaches.
- Risks/study notes: this is a narrow behavioral test for libbpf skeleton attach policy, not verifier logic. It depends on whatever hook the BPF side uses being triggerable by `usleep(1)`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoload.c`
- Purpose: validates autoload gating at load time, especially that a broken program can be excluded so the rest of the object still loads and attaches.
- Important symbols: `test_autoload()`, `bpf_program__set_autoload(skel->progs.prog3, false)`, and `CHECK(...)` assertions on `prog*_called`.
- Dependencies/config: uses `test_autoload.skel.h`; assumes `prog3` is intentionally unloadable and that successful attach is observable through BSS flags.
- Integration role: exercises the common libbpf workflow of `open()` -> selectively disable autoload -> `load()` -> `attach()`.
- Risks/study notes: the final assertions intentionally expect `prog1`/`prog2` not to fire and `prog3`’s call flag state to remain set from its own logic or preexisting value semantics; this test is only understandable together with the BPF object layout.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bad_struct_ops.c`
- Purpose: negative tests for struct_ops loading failures and libbpf diagnostics.
- Important symbols: `invalid_prog_reuse()` captures libbpf logs and matches the “invalid reuse of prog” message; `unused_program()` checks that an unreferenced struct_ops program still autoloads and then fails load.
- Dependencies/config: requires `start_libbpf_log_capture()` / `stop_libbpf_log_capture()`, and generated skeletons `bad_struct_ops.skel.h` / `bad_struct_ops2.skel.h`.
- Integration role: validates that loader-side struct_ops integrity checks emit stable, actionable messages.
- Risks/study notes: assertions depend on exact log substrings, so message wording changes can break the test without functional regressions. It is explicitly testing loader diagnostics, not runtime behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bind_perm.c`
- Purpose: tests cgroup bind permission enforcement for privileged ports using BPF cgroup hooks.
- Important symbols: `create_netns()`, `try_bind()`, `test_bind_perm()`. The test toggles `CAP_NET_BIND_SERVICE` and attempts binds on ports `110` and `111`.
- Dependencies/config: requires network namespace creation, cgroup join via `test__join_cgroup("/bind_perm")`, capability helpers from `cap_helpers.h`, and `bind_perm.skel.h`.
- Integration role: confirms BPF bind hooks can deny privileged bind attempts when process capabilities are reduced, for both IPv4 and IPv6.
- Risks/study notes: environment-sensitive. Namespace setup, cgroup support, and capability mutation all need to work. Port choice is deliberate: `110` is privileged, `111` is not.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bloom_filter_map.c`
- Purpose: end-to-end validation of `BPF_MAP_TYPE_BLOOM_FILTER`, including creation constraints, update/lookup semantics, and map-in-map use.
- Important symbols: `test_fail_cases()`, `test_success_cases()`, `setup_progs()`, `check_bloom()`, `test_inner_map()`.
- Dependencies/config: uses raw map syscalls (`bpf_map_create`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_map_delete_elem`) and `bloom_filter_map.skel.h`; `SYS_getpgid` is used as a trigger for attached programs.
- Integration role: covers both UAPI validation and BPF program interaction with bloom filter maps, including inner-map placement inside an outer map and cleanup via deletion from the outer map.
- Risks/study notes: bloom filters have probabilistic semantics, but this test uses controlled inserted values and BPF-side checks to avoid false-positive ambiguity. It also codifies unsupported flags like `BPF_F_NO_PREALLOC`.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_cookie.c`
- Purpose: verifies cookie propagation across many attachment types: kprobe, kprobe_multi, uprobe, uprobe_multi, tracepoint, perf event, trampoline/fentry/fexit/fmod_ret, LSM, tp_btf, and raw tracepoint.
- Important symbols: `kprobe_subtest()`, `uprobe_subtest()`, `tp_subtest()`, `pe_subtest()`, `tracing_subtest()`, `lsm_subtest()`, `tp_btf_subtest()`, `raw_tp_subtest()`, plus `verify_tracing_link_info()` and `verify_raw_tp_link_info()`.
- Dependencies/config: heavy libbpf API coverage, multiple skeletons (`test_bpf_cookie`, `kprobe_multi`, `uprobe_multi`), kallsyms loading, `env.has_testmod`, `stack_mprotect()`, perf event syscalls, and local helper functions declared from another test TU.
- Integration role: this is a cross-API ABI test for per-link cookie storage, retrieval, and execution-time visibility. It also exercises both low-level fd-based link creation and high-level libbpf attach helpers.
- Risks/study notes: very environment-dependent. Some subtests need test modules, specific hooks, or kernel features. A few checks validate link-info UAPI layout, so struct field regressions surface here quickly.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_gotox.c`
- Purpose: validates indirect-jump / jump-table support using `BPF_MAP_TYPE_INSN_ARRAY`, including verifier offset rules and libbpf map dedup behavior.
- Important symbols: `check_one_switch()`, `check_two_switches()`, `check_big_jump_table()`, `check_one_map_two_jumps()`, `check_ldimm64_off_load()`, `check_ldimm64_off_gotox()`, `check_ldimm64_off_gotox_llvm()`. Core helpers are `create_jt_map()`, `prog_load()`, `allow_offsets()`, `reject_offsets()`.
- Dependencies/config: uses `bpf_gotox.skel.h`, raw program load/test-run syscalls, `BPF_MAP_TYPE_INSN_ARRAY`, and program/map info inspection to ensure only one insn-array map exists for shared jump tables.
- Integration role: mixes skeleton-backed behavioral tests with raw handcrafted instruction streams to probe verifier acceptance boundaries for map-value-based jump offsets.
- Risks/study notes: highly verifier-ABI sensitive. The negative-offset and alignment rules are encoded precisely; any verifier relaxation/tightening will move these expectations. `skel->data->skip` gates unsupported environments.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_insn_array.c`
- Purpose: tests instruction-array map translation behavior: mapping original instruction offsets to post-verifier/JIT-transformed offsets, plus usage restrictions.
- Important symbols: `__check_success()`, `check_one_to_one_mapping()`, `check_simple()`, `check_deletions()`, `check_blindness()`, `check_load_unfrozen_map()`, `check_no_map_reuse()`, `check_bpf_no_lookup()`.
- Dependencies/config: architecture-gated to `x86_64`, `powerpc`, or `aarch64`; uses raw `bpf_prog_load` with `fd_array` load opts, `bpf_map_freeze()`, and sysctl writes to `/proc/sys/net/core/bpf_jit_harden`.
- Integration role: validates kernel-side bookkeeping for `struct bpf_insn_array_value.{orig_off,xlated_off}` under instruction insertion, deletion, and JIT hardening “blinding”.
- Risks/study notes: mutating `bpf_jit_harden` is invasive and privileged; cleanup restores the old value but failure paths matter. This file also documents hard restrictions: frozen maps only, single-program ownership, and no BPF-side lookup use of insn-array maps.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter.c`
- Purpose: large coverage suite for BPF iterators across kernel object types, task-scoped filters, map iterators, storage iterators, file-backed iterators, pinned iterators, and seq_file overflow behavior.
- Important symbols: generic helpers `do_dummy_read_opts()`, `do_read_map_iter_fd()`, `read_fd_into_buffer()`, then many focused tests like `test_task_tid()`, `test_task_sleepable()`, `test_task_btf()`, `test_overflow()`, `test_bpf_hash_map()`, `test_bpf_sk_storage_map()`, `test_task_vma_offset()`.
- Dependencies/config: many generated skeletons, pthreads, fork/wait, pidfd, iterator link info structs, RCU synchronization helpers, networking/socket creation, and BPF map iteration UAPIs. Several tests intentionally destroy link/object state before continuing to read from iterator FDs.
- Integration role: this is a central integration test for iterator attach/filter/create/read semantics and for special iterator-backed map/storage lifetimes.
- Risks/study notes: extremely environment-sensitive and broad. Some checks compare iterator output with `/proc/<pid>/maps`; others rely on task/thread counts, seq restart semantics, or double-`kern_sync_rcu()` cleanup timing. When studying, separate “attach/filter correctness” from “resource lifetime” and “seq_file overflow/restart” cases.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt.c`
- Purpose: tests a BPF TCP iterator program that changes congestion control on live sockets via `bpf_setsockopt`.
- Important symbols: `create_netns()`, `set_bpf_cubic()`, `check_bpf_dctcp()`, `make_established()`, `do_bpf_iter_setsockopt()`, `serial_test_bpf_iter_setsockopt()`.
- Dependencies/config: needs a fresh netns with loopback up, network helpers to create listeners/reuseport groups, and three skeletons: iterator program plus `bpf_cubic` and `bpf_dctcp` struct_ops congestion-control implementations.
- Integration role: validates that an iterator can traverse listen, reuseport, established, and accepted sockets and switch all of them from `bpf_cubic` to `bpf_dctcp`.
- Risks/study notes: serial-only and privileged. The `random_retry` knob suggests the BPF side exercises retry logic under iterator traversal; the user space side only verifies final socket option state.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt_unix.c`
- Purpose: iterator-based `setsockopt`/`getsockopt` test for AF_UNIX sockets.
- Important symbols: `create_unix_socket()`, `test_sndbuf()`, `test_bpf_iter_setsockopt_unix()`. The BPF side writes expected `SO_SNDBUF` results into `data`/`bss`.
- Dependencies/config: uses abstract UNIX socket binding (`sun_path = ""`) and `bpf_iter_setsockopt_unix.skel.h`.
- Integration role: complements the TCP iterator test with a simpler Unix-domain case and validates BPF-modified send-buffer semantics across a small matrix (`NR_CASES = 5`).
- Risks/study notes: the test hinges on kernel socket-option doubling/normalization behavior, so the BPF and userspace expectations must match exactly.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_loop.c`
- Purpose: validates the `bpf_loop` helper across nominal, early-stop, null-context, invalid-flag, nested-call, dynamic-callback, and stack/map-update scenarios.
- Important symbols: `check_nr_loops()`, `check_callback_fn_stop()`, `check_null_callback_ctx()`, `check_invalid_flags()`, `check_nested_calls()`, `check_non_constant_callback()`, `check_stack()`.
- Dependencies/config: `bpf_loop.skel.h`, a triggerable attached program, and one map used by the stack test.
- Integration role: confirms helper return values and side effects are correctly surfaced in BSS and that verifier/runtime support nested loops and non-constant callback dispatch.
- Risks/study notes: `nr_loops = -1` is intentionally used as an overflow/max-limit test expecting `-E2BIG`. The stack test is less about looping semantics and more about safe stack/map interactions inside repeated callbacks.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_mod_race.c`
- Purpose: race reproducer for module lifetime issues around `btf_try_get_module` during module load failure, targeting both ksym and kfunc reference paths.
- Important symbols: `test_bpf_mod_race_config()`, `load_module_thread()`, `test_setup_uffd()`, static `state`, and the `test_config` table for `ksym_race` vs `kfunc_call_race`.
- Dependencies/config: uses `userfaultfd`, `mmap`, fmod_ret injection via `bpf_mod_race.skel.h`, module helpers `load_bpf_testmod()`/`unload_bpf_testmod()`, and two failing skeletons used as the race victims.
- Integration role: deliberately blocks module init in BPF, then attempts a second BPF program load that should fail with `ENXIO` instead of taking a ref on an uninitialized/freed module.
- Risks/study notes: very timing-sensitive but carefully synchronized through `userfaultfd` events and shared state. The cleanup path restores `bpf_testmod`; if that restoration fails, later selftests could cascade.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_nf.c`
- Purpose: tests BPF netfilter conntrack helpers in XDP and TC contexts, plus verifier rejections for invalid helper usage.
- Important symbols: `test_bpf_nf_ct()`, `test_bpf_nf_ct_fail()`, `test_bpf_nf_fail_tests[]`. The success path checks many errno/value fields in `bss`/`data`; the fail path matches verifier log substrings.
- Dependencies/config: requires `iptables-legacy`, local TCP server/client setup, `pkt_v4` test packet input, and skeletons `test_bpf_nf` and `test_bpf_nf_fail`.
- Integration role: validates helper behavior for lookup/allocation/insertion/status/timeout/NAT/zone operations and ensures incorrect helper sequencing or pointer usage is rejected at verification time.
- Risks/study notes: depends on external tool availability and real conntrack state. Like other verifier-log tests, error-message substrings are part of the expected ABI here.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_id.c`
- Purpose: UAPI regression test for BPF prog/map/link ID enumeration and info retrieval.
- Important symbols: `serial_test_bpf_obj_id()`, arrays of `prog_infos`, `map_infos`, `link_infos`, and loops over `bpf_*_get_next_id()`.
- Dependencies/config: loads `./test_obj_id.bpf.o` as a raw tracepoint program, attaches it, writes to its array map, and inspects returned info fields including names, IDs, map IDs, load time, UID, xlated/jited instruction buffers, and raw-tracepoint target name.
- Integration role: exercises both per-FD info APIs and global ID iteration APIs, including negative cases like `id=0` and `nr_map_ids=1` with `map_ids=NULL`.
- Risks/study notes: time comparison uses `CLOCK_REALTIME` and `CLOCK_BOOTTIME` to reconstruct absolute load time with a tolerance window. Some memcmp-based checks are brittle if kernel info structs gain nonzero padding differences.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_obj_pinning.c`
- Purpose: validates pin/get semantics for BPF objects in both mounted bpffs and detached `fsmount`-style BPF FS contexts.
- Important symbols: `bpf_obj_pinning_detached()`, `validate_pin()`, `validate_get()`, `bpf_obj_pinning_mounted()`, and `enum path_kind` covering absolute path, cwd-relative path, and dirfd-relative path.
- Dependencies/config: raw mount syscalls (`fsopen`, `fsconfig`, `fsmount`), `bpf_obj_pin_opts` / `bpf_obj_get_opts` with `BPF_F_PATH_FD`, and simple array maps.
- Integration role: proves that pinning and retrieval can happen without exposing the BPF FS in the global filesystem namespace, and that libbpf path handling works across all three path modes.
- Risks/study notes: detached mount coverage is especially ABI-focused and requires newer mount APIs. Cleanup closes fds but does not expose the detached mount, which is the point of the test.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_qdisc.c`
- Purpose: tests BPF qdisc struct_ops registration and qdisc attachment through tc hook APIs, including default-qdisc behavior.
- Important symbols: `do_test()`, `test_fifo()`, `test_fq()`, `test_qdisc_attach_to_mq()`, `test_qdisc_attach_to_non_root()`, `test_incompl_ops()`, `test_default_qdisc_attach_to_mq()`.
- Dependencies/config: uses tc hook configuration with `attach_point = BPF_TC_QDISC`, custom qdisc names (`bpf_fifo`, `bpf_fq`), shelling out to `ip`/`tc`, and skeletons for working and intentionally incomplete qdisc ops.
- Integration role: covers both data-path exercise via `send_recv_data()` and control-plane validation for attach restrictions, mq parent support, and sysctl-driven default qdisc instantiation.
- Risks/study notes: depends on real netdev/qdisc tooling and root privileges. The “default qdisc” test mutates `/proc/sys/net/core/default_qdisc` and must restore it.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_tcp_ca.c`
- Purpose: comprehensive struct_ops TCP congestion-control test suite covering custom algorithms, autoattach, fallback behavior, link update/replace, unsupported ops, and kfunc eligibility.
- Important symbols: `test_dctcp()`, `test_cubic()`, `test_dctcp_autoattach_map()`, `test_invalid_license()`, `test_dctcp_fallback()`, `test_update_ca()`, `test_link_replace()`, `test_tcp_ca_kfunc()`.
- Dependencies/config: many skeletons (`bpf_dctcp`, `bpf_cubic`, `tcp_ca_update`, `bpf_cc_cubic`, negative cases), network helpers for loopback TCP sessions, and libbpf print-hook interception for verifier/log matching.
- Integration role: validates both steady-state packet flow under BPF congestion control and control-plane operations like struct_ops map attach, map update through link replacement, and selective autoattach for maps.
- Risks/study notes: combines runtime socket behavior with loader diagnostics, so failures can come from verifier policy, struct_ops ABI, or actual congestion-control execution. The fallback and update tests are especially valuable for studying link/map rebinding semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_verif_scale.c`
- Purpose: scale/regression harness for verifier performance and acceptance across large or loop-heavy BPF objects.
- Important symbols: `check_load()`, `scale_test()`, and many tiny wrappers like `test_verif_scale_pyperf600()`, `test_verif_scale_loop3_fail()`, `test_verif_scale_strobemeta()`.
- Dependencies/config: opens prebuilt `.bpf.o` files by name, sets explicit program type and flags, and optionally enables debug logging through a custom `libbpf_debug_print()` when `env.verifier_stats` is enabled.
- Integration role: isolates object loading cost/acceptance from runtime behavior; each wrapper encodes which object/type combinations should pass or fail.
- Risks/study notes: this file says almost nothing about individual program contents; its value is the expected verifier outcome matrix. The debug printer is narrowly filtering verifier-log output.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_maps_access.c`
- Purpose: exercises bpftool’s ability to read, write, delete, iterate, and create nested maps under a BPF LSM/security policy that protects selected maps.
- Important symbols: `general_setup()`, `test_basic_access()`, helpers that format bpftool commands (`lookup_map_value()`, `write_map_value()`, `iterate_on_map_values()`, `create_inner_map()`, `create_outer_map()`), and `tests[]`.
- Dependencies/config: requires bpftool command helpers, a loaded `security_bpf_map` skeleton enforcing access control, bpffs pin dir creation, and external `bpf_iter_map_elem.bpf.o` for iterator pinning.
- Integration role: validates command-line access paths by both map name and pinned path, under protected vs unprotected policy, and checks nested `hash_of_maps` creation/update flows.
- Risks/study notes: assertions invert bpftool exit-code expectations for protected writes/deletes through `write_must_fail`. This is an integration test spanning BPF policy, bpftool CLI, and bpffs state.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpftool_metadata.c`
- Purpose: verifies bpftool exposes BPF program metadata from `.rodata`/metadata maps in both plain-text and JSON output.
- Important symbols: `run_test()`, `check_metadata()`, and `tests[]` for `metadata_unused.bpf.o` and `metadata_used.bpf.o`.
- Dependencies/config: uses bpftool helpers, a temporary bpffs dir, program pinning, and checks the metadata map name `metadata.rodata`.
- Integration role: tests the user-visible reporting layer, not runtime execution: load program, show pinned prog, parse output tokens, and confirm the metadata map is discoverable by name.
- Risks/study notes: output-token matching is intentionally lightweight and format-sensitive. The two fixtures differ only in expected metadata values, which makes this a clean CLI-output regression test.
