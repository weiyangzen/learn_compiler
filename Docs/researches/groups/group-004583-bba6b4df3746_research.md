## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_list.c`
- Purpose: host-side selftest for BPF linked-list support, covering verifier rejection paths, successful push/pop/list-in-list execution, and kernel BTF validation rules around `bpf_list_head`/`bpf_list_node`.
- Important symbols/config: `linked_list_fail_tests[]` enumerates expected verifier errors by program name; `test_linked_list_fail_prog()` opens `linked_list_fail` with a large `kernel_log_buf` and asserts substring matches; `test_linked_list_success()` runs multiple skeleton programs by mode (`PUSH_POP`, `PUSH_POP_MULT`, `LIST_IN_LIST`, `TEST_ALL`) and optionally clears backing maps with `clear_fields()`.
- Dependencies/integration: uses libbpf skeletons `linked_list*.skel.h`, `bpf_prog_test_run_opts()` with `pkt_v4`, and direct BTF construction APIs (`btf__add_struct`, `btf__add_field`, `btf__add_decl_tag`, `btf__load_into_kernel`) to validate kernel-side type rules.
- Risks/study notes: many assertions depend on exact verifier log text and exact BTF type IDs/offsets, so this file is brittle to verifier/BTF diagnostic wording changes; the BTF subtests are especially valuable for understanding ownership-cycle, missing-lock, and `contains:` decl-tag semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_maps.c`
- Purpose: validates linked BPF objects/maps behavior by loading and attaching `linked_maps` and checking exported `.bss` outputs after a syscall trigger.
- Important symbols/config: `test_linked_maps()` expects `output_first1 == 2000`, `output_second1 == 2`, and `output_weak1 == 2`, implying link-time symbol resolution/order is the property under test.
- Dependencies/integration: depends on `linked_maps.skel.h`, `linked_maps__open_and_load()`, `linked_maps__attach()`, and `SYS_getpgid` as the runtime trigger.
- Risks/study notes: extremely compact test, so most semantics live in the BPF object; host-side value checks are the only visible contract.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_vars.c`
- Purpose: tests link-time resolution of BSS/data/rodata globals, including weak symbol winner selection across linked BPF objects.
- Important symbols/config: pre-load initialization of `input_bss1/2` and `input_bss_weak`; post-trigger assertions distinguish BSS sums and “winner” constants from data (`10`) and rodata (`100`).
- Dependencies/integration: uses `linked_vars__open()`, mutates skeleton `.bss` before `linked_vars__load()`, then attaches and triggers via `SYS_getpgid`.
- Risks/study notes: assertions encode specific linker precedence behavior; good file to study when learning how libbpf skeleton sections expose mutable pre-load globals.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/livepatch_trampoline.c`
- Purpose: verifies tracing trampolines against livepatched functions, including both attach-order cases (`fentry` first vs `fexit` first).
- Important symbols/config: `LIVEPATCH_ENABLED_PATH`; `load_livepatch()` loads `samples/livepatch/livepatch-sample.ko` from `KBUILD_OUTPUT` or a relative tree; `read_proc_cmdline()` reads `/proc/cmdline` to hit the patched path; `__test_livepatch_trampoline()` asserts `fentry_hit`/`fexit_hit`.
- Dependencies/integration: relies on `testing_helpers.h` module helpers, `/sys/kernel/livepatch`, system module state, and `livepatch_trampoline.skel.h`.
- Risks/study notes: environment-heavy and stateful; explicit retry/unload logic handles leftover modules from prior runs. Good reference for tests that must coordinate kernel config, modules, and tracing attach order.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/load_bytes_relative.c`
- Purpose: exercises a cgroup skb program that uses relative packet-byte loading helpers, validating success via a result map after a real socket connection.
- Important symbols/config: joins cgroup `/load_bytes_relative`, loads raw object `./load_bytes_relative.bpf.o` as `BPF_PROG_TYPE_CGROUP_SKB`, finds program `load_bytes_relative`, and checks `test_result[0] == 1`.
- Dependencies/integration: uses `network_helpers` for a server/client connection and manual libbpf object/program/map lookup APIs instead of a generated skeleton.
- Risks/study notes: minimal cleanup-on-goto structure; demonstrates classic pre-skeleton selftest style and how network traffic is used to validate a map side effect.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/local_kptr_stash.c`
- Purpose: validates local kptr stashing/unstashing/refcount behavior with both success and verifier-failure suites.
- Important symbols/config: several focused runners (`stash_rb_nodes`, `stash_plain`, `stash_local_with_root`, `unstash_rb_node`, `refcount_acquire_without_unstash`, `stash_refcounted_node`) all use `bpf_prog_test_run_opts()` and inspect return values like `42`/`2`.
- Dependencies/integration: depends on `local_kptr_stash.skel.h`, `local_kptr_stash_fail.skel.h`, and packet-backed test runs using `pkt_v4`.
- Risks/study notes: host side mostly asserts sequencing and return-value contracts; the test names show the semantic surface: stash plain values, stash tree nodes, unstash, and refcount acquisition without removal.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_buf.c`
- Purpose: tests libbpf/kernel verifier/BTF log-buffer routing across object load, per-program load, `bpf_prog_load()`, and `bpf_btf_load()`.
- Important symbols/config: custom `libbpf_print_cb()` accumulates libbpf logs into `libbpf_log_buf`; `obj_load_log_buf()` compares object-level, per-program, and print-callback logs across two rounds; `bpf_prog_load_log_buf()` and `bpf_btf_load_log_buf()` validate `log_level` behavior for good/bad inputs.
- Dependencies/integration: uses `test_log_buf.skel.h`, raw BPF instruction arrays, BTF construction APIs, and libbpf print-hooking via `libbpf_set_print()`.
- Risks/study notes: heavily dependent on exact diagnostic substrings and successful retry behavior; very useful for understanding how libbpf multiplexes object log buffers, per-program log buffers, and fallback print logging.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/log_fixup.c`
- Purpose: validates libbpf “fixup” augmentation of verifier logs for CO-RE relocation failures, missing maps, and unresolved kfuncs, including truncation handling.
- Important symbols/config: `bad_core_relo()` varies `log_buf_size` and `TRUNC_*` mode while forcing `BPF_LOG_FIXED`; other helpers selectively autoload `bad_relo_subprog`, `use_missing_map`, and `use_missing_kfunc`.
- Dependencies/integration: relies on `test_log_fixup.skel.h` and direct per-program log-buffer configuration APIs.
- Risks/study notes: assertions distinguish original verifier-log truncation from libbpf-added message patch truncation; good study file for log post-processing semantics, not BPF runtime semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_and_delete.c`
- Purpose: covers `bpf_map__lookup_and_delete_elem()` semantics for hash, percpu hash, LRU hash, and LRU percpu hash maps.
- Important symbols/config: `setup_prog()` mutates skeleton map type/max entries before load; `fill_values()` and `fill_values_percpu()` seed maps; `trigger_tp()` uses a tracepoint-triggered BPF program to insert a new key/value for LRU eviction tests.
- Dependencies/integration: uses `test_lookup_and_delete.skel.h`, `SYS_getpgid` trigger, and direct map syscalls for lookup/delete verification.
- Risks/study notes: LRU tests deliberately rely on eviction of key `1` when inserting key `3`; percpu cases verify one-value-per-CPU shape versus only-current-CPU mutation.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_key.c`
- Purpose: validates keyring lookup/release kfuncs from BPF, including skip behavior when the kernel lacks the kfuncs.
- Important symbols/config: custom `libbpf_print_cb()` watches for unresolved externs `bpf_lookup_user_key`, `bpf_key_put`, `bpf_lookup_system_key`; test mutates `.bss` fields `monitored_pid`, `key_serial`, `flags`, and `key_id` and uses `bpf_prog_get_next_id()` as the trigger.
- Dependencies/integration: depends on Linux keyring constants (`KEY_SPEC_THREAD_KEYRING`, `KEY_LOOKUP_CREATE`, `KEY_LOOKUP_PARTIAL`) and `test_lookup_key.skel.h`.
- Risks/study notes: uses libbpf log interception as feature detection instead of probing support directly; assertions focus on syscall success/failure, not returned key contents.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lru_bug.c`
- Purpose: regression test for a preallocated LRU map bug where `prealloc_lru_pop` could incorrectly call `check_and_init_map_value`.
- Important symbols/config: single attach/load path, tiny `usleep(1)` trigger window, final assertion on `skel->data->result`.
- Dependencies/integration: uses `lru_bug.skel.h` and whatever attached program fires asynchronously after attach.
- Risks/study notes: terse regression test with very little host scaffolding; meaning is entirely encoded in the asserted data flag and the comment.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_bdev.c`
- Purpose: integration test for BPF LSM block-device integrity hooks around `dm-verity` setup and `security_bdev_setintegrity()`.
- Important symbols/config: helper `run_cmd()` shells out to `modprobe`, `losetup`, `veritysetup`, `dmsetup`; `struct verity_info` mirrors the BPF-side map value; test verifies `has_roothash`, `sig_valid`, `setintegrity_cnt`, and `alloc_count`.
- Dependencies/integration: requires root, loop devices, `dm-verity`, `veritysetup`, temporary images in `/tmp`, and `lsm_bdev.skel.h`.
- Risks/study notes: highly environment-dependent and shell-command heavy; useful example of selftests that drive real storage stack state, but also fragile to host tooling/module availability.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lsm_cgroup.c`
- Purpose: functional test of `BPF_LSM_CGROUP` program attach/query/replace/link-update behavior plus runtime policy effects on socket operations.
- Important symbols/config: `query_prog_cnt()` queries attached programs and optionally filters by attach BTF function; `test_lsm_cgroup_functional()` attaches multiple programs (`socket_alloc`, `socket_clone`, `socket_post_create`, `socket_bind`) via both prog-attach and link APIs, exercises replacement, reuse across cgroups, and runtime socket policy counters in `.bss`.
- Dependencies/integration: depends on `lsm_cgroup*.skel.h`, cgroup helpers, vmlinux BTF, socket/network helpers, and BPF link/query APIs.
- Risks/study notes: mixes attach-topology assertions with functional networking assertions, so failures can come from many layers; strong file for studying BPF LSM cgroup attachment lifecycle and trampoline reuse.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_helpers.h`
- Purpose: shared helpers for LWT selftests, mainly namespace setup and packet waiting/filtering.
- Important symbols/config: `RUN_TEST(name)` wrapper creates/deletes `NETNS` and runs `test_<name>()`; `__expect_icmp_ipv4()` validates ICMP echo payload shape; `wait_for_packet()` uses `select()` + `read()` with retry logic and a caller-supplied `filter_t`.
- Dependencies/integration: depends on `NETNS` macro supplied by including tests, `open_netns()/close_netns()` from `test_progs.h`, and Linux networking headers.
- Risks/study notes: `select()` mutates timeout so the helper copies it each loop; packet filters are intentionally minimal and only suitable for the specific ICMP payload-driven tests.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_ip_encap.c`
- Purpose: end-to-end namespace topology test for LWT IP/GRE encapsulation on ingress and egress, with IPv4/IPv6 and optional VRF variants.
- Important symbols/config: builds three namespaces and two parallel routes (“top” direct and “bottom” GRE path), installs LWT routes using sections `encap_gre`/`encap_gre6`, validates ping success/failure transitions, and includes `test_gso_fix()` for large TCP payload handling.
- Dependencies/integration: heavy use of `SYS()` shelling to `ip`, namespace helpers, `network_helpers`, and raw object `test_lwt_ip_encap.bpf.o`.
- Risks/study notes: topology construction is intricate and stateful; comments are essential because most semantics live in route programming. Good reference for how LWT tests encode routing scenarios without skeleton-based attachment.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_misc.c`
- Purpose: wrapper entry for the `lwt_misc` generated test suite.
- Important symbols/config: `test_lwt_misc()` is only `RUN_TESTS(lwt_misc)`.
- Dependencies/integration: entirely delegated to `lwt_misc.skel.h`-generated subtests.
- Risks/study notes: no host-side detail beyond suite dispatch.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_redirect.c`
- Purpose: namespace-isolated regression suite for `lwt_xmit` redirect programs, testing both normal redirect delivery and “don’t crash” failure cases.
- Important symbols/config: sets up two LWT routes (`CIDR_TO_INGRESS`, `CIDR_TO_EGRESS`) pointing at sections chosen by `INGRESS_SEC()`/`EGRESS_SEC()`, uses ping destination’s last octet as target ifindex, and validates capture via tap/tun FD or packet socket.
- Dependencies/integration: uses `lwt_helpers.h`, `open_tuntap()`, raw object `test_lwt_redirect.bpf.o`, and a dedicated thread to isolate namespace effects.
- Risks/study notes: explicit warning that tests may crash the kernel; “success” for several cases means only surviving device-down/carrier-down situations, not receiving packets.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_reroute.c`
- Purpose: tests LWT rerouting (`lwt_xmit`) via skb marks and alternate routing-table lookup, including qdisc-drop regression coverage.
- Important symbols/config: `setup()` creates a tun target, adds a BPF xmit route on `TEST_CIDR`, and installs `ip rule`/table `100`; `overflow_fq()` uses `SO_TXTIME` to overflow `fq` and trigger qdisc drops.
- Dependencies/integration: uses `lwt_helpers.h`, raw object `test_lwt_reroute.bpf.o`, and thread-based namespace isolation like `lwt_redirect.c`.
- Risks/study notes: comments note only xmit hook is covered; the abnormal test is intentionally survival-oriented rather than behavior-precise.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_seg6local.c`
- Purpose: constructs a six-namespace SRv6 path to validate `seg6local End.BPF` actions chained with standard SR behaviors.
- Important symbols/config: `setup()` creates veth chain, addresses, routes, SRv6 endpoints (`encap_srh`, `add_egr_x`, `pop_egr`, `inspect_t`), and forwarding sysctls; `test_lwt_seg6local()` sends a UDP payload `"foobar"` from NS1 to NS6 and asserts receipt.
- Dependencies/integration: uses raw object `test_lwt_seg6local.bpf.o`, namespace helpers, and socket helpers.
- Risks/study notes: topology/setup comments are crucial; this is a high-value integration test for SRH manipulation order and endpoint chaining, but host-side only observes end-to-end delivery.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_btf.c`
- Purpose: regression tests around map-BTF lifetime and deferred free ordering for ordinary maps and map-in-map cases.
- Important symbols/config: `do_test_normal_map_btf()` duplicates an array map FD, creates many percpu arrays to slow deferred frees, syncs RCU, then drops references; `do_test_map_in_map_btf()` duplicates `inner_array`, deletes it from `outer_array`, waits, then closes the final FD.
- Dependencies/integration: depends on `normal_map_btf.skel.h`, `map_in_map_btf.skel.h`, `kern_sync_rcu()`, and duplicate map FDs to control lifetime.
- Risks/study notes: timing-based (`usleep`) and lifetime-sensitive; study as a map/BTF reference-count test rather than functional map access test.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_excl.c`
- Purpose: validates exclusive-map access restrictions tied to a designated BPF program.
- Important symbols/config: `bpf_map__set_exclusive_program()` marks `excl_map`; allowed test autoloads only `should_have_access`, denied test autoloads only `should_not_have_access` and expects `-EACCES`.
- Dependencies/integration: uses `map_excl.skel.h` and skeleton autoload toggling to shape which program references the map at load time.
- Risks/study notes: concise verifier/load-time policy test; useful when studying program-to-map access scoping, but all semantics are enforced during load, not runtime.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_in_map.c`
- Purpose: covers concurrent access/update safety for map-in-map plus hash-table-of-maps update/delete edge cases.
- Important symbols/config: `test_map_in_map_access()` runs one thread repeatedly replacing an inner map while another triggers a BPF program that accesses the old map; helper routines `add_del_fd_htab()`, `overwrite_fd_htab()`, `lookup_delete_fd_htab()`, `batched_lookup_delete_fd_htab()` validate user API behavior for outer hash maps.
- Dependencies/integration: uses `access_map_in_map.skel.h`, `update_map_in_htab.skel.h`, threads/barriers, and `SYS_getpgid` as the in-BPF access trigger.
- Risks/study notes: concurrency path is timing-sensitive but barrier-coordinated; good study file for observing which map-of-map operations are intentionally unsupported (`lookup_and_delete` on htab of maps).

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_init.c`
- Purpose: validates per-CPU map element initialization on slot reuse and exercises libbpf/kernel error reporting for invalid `bpf_map_create()` options.
- Important symbols/config: `test_pcpu_map_init()` and `test_pcpu_lru_map_init()` verify only the current CPU’s slot is initialized after BPF-side insertion into reused entries; `test_map_create_*` helpers assert exact failure log strings and `log_true_size`; `test_common_attr_padding()` checks `BPF_COMMON_ATTRS` padding rejection with `E2BIG`.
- Dependencies/integration: uses `test_map_init.skel.h`, dynamic map type/max-entry mutation, cgroup/tracepoint triggers, and map-create log options.
- Risks/study notes: split between runtime map semantics and API-validation semantics; failure-string checks are brittle but document expected libbpf preflight validation.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr.c`
- Purpose: serial test suite for map-held kptr reference semantics, including success cases, release after RCU grace periods, and failure suite dispatch.
- Important symbols/config: `test_map_kptr_success()` runs several refcount-check programs, then optionally mutates/deletes many map types and decrements `skel->data->ref` to observe release paths; `kern_sync_rcu_tasks_trace()` triggers an auxiliary program to wait for `rcu_tasks_trace`; `wait_for_map_release()` polls a `count_ref` program until refcount stabilizes.
- Dependencies/integration: relies on `map_kptr*.skel.h`, `rcu_tasks_trace_gp.skel.h`, packet-based test runs, and both regular RCU and `rcu_tasks_trace`.
- Risks/study notes: lifetime/refcount assertions are subtle and timing-sensitive; this is a core study file for understanding how map element deletion and deferred free interact with referenced kernel objects.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr_race.c`
- Purpose: regression tests for leaked references/races when maps containing kptrs are freed (`htab`, `percpu_htab`, and sock local-storage map cases).
- Important symbols/config: `get_map_id()` extracts runtime map IDs; `read_refs()` uses a BPF program to read total refs; each test creates a “watcher” skeleton attaching fentry/fexit probes (`map_put`, `htab_map_free`, `sk_map_free`) to detect when the target map is freed, then asserts refcount is `2`.
- Dependencies/integration: uses `map_kptr_race.skel.h`, packet test runs or live socket traffic, and `kern_sync_rcu()` to drive deferred cleanup.
- Risks/study notes: race-oriented and asynchronous; the watcher pattern is the main study point here, not the specific packet/socket triggers.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lock.c`
- Purpose: concurrency test for map spin-lock correctness under parallel BPF execution and userspace map access with `BPF_F_LOCK`.
- Important symbols/config: four `spin_lock_thread()` workers repeatedly `bpf_prog_test_run_opts()` the same program; two `parallel_map_access()` workers repeatedly locked-look up hash/array maps and verify a consistency invariant across `vars[1..16]`.
- Dependencies/integration: loads raw object `test_map_lock.bpf.o`, finds maps by name, seeds `hash_map`, and uses pthreads.
- Risks/study notes: detects torn reads via a simple replicated-random-value invariant; compact but effective example of selftests stress-driving both kernel-side and userspace lock-aware map access.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lookup_percpu_elem.c`
- Purpose: checks BPF-side lookup of a single CPU’s element from percpu maps and aggregation of observed values.
- Important symbols/config: initializes user buffers so CPU `i` stores value `i`, computes expected arithmetic-series sum, updates three percpu map types, triggers by `getuid`, and asserts BPF `.bss` sums match.
- Dependencies/integration: uses `test_map_lookup_percpu_elem.skel.h`, skeleton rodata for `my_pid` and `nr_cpus`, and direct map updates.
- Risks/study notes: straightforward correctness test; good minimal reference for per-CPU map value layout from userspace.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ops.c`
- Purpose: validates helper-return semantics for map update/delete, queue/stack push-peek-pop, and map-for-each operations through attached BPF programs.
- Important symbols/config: `setup()` loads/attaches `test_map_ops`, pins `pid` in rodata, and the syscall wrappers (`map_update`, `map_delete`, etc.) serve purely as triggers; `.bss->err` captures helper outcomes such as `-EEXIST`, `-ENOENT`, `-E2BIG`, `-EINVAL`.
- Dependencies/integration: depends on `test_map_ops.skel.h` and multiple syscalls as trace triggers.
- Risks/study notes: host-side logic is intentionally thin; this file documents expected errno surfaces for BPF map helper variants.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_ptr.c`
- Purpose: tests map-pointer handling in a local skeleton (`.lskel`) setup, including ringbuf sizing and a cg_skb program run.
- Important symbols/config: opens `map_ptr_kern.lskel`, overrides `m_ringbuf.max_entries` with `getpagesize()`, writes `page_size` into `.bss`, and expects a nonzero program return from `cg_skb`.
- Dependencies/integration: depends on local-skeleton API shape (`skel->progs.cg_skb.prog_fd`) rather than regular skeleton interfaces.
- Risks/study notes: host side reveals almost nothing about the underlying pointer behavior; useful mainly as an example of mutating map definitions before local-skeleton load.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mem_rdonly_untrusted.c`
- Purpose: wrapper entry for the `mem_rdonly_untrusted` suite.
- Important symbols/config: `test_mem_rdonly_untrusted()` only calls `RUN_TESTS(mem_rdonly_untrusted)`.
- Dependencies/integration: delegates entirely to generated subtests from `mem_rdonly_untrusted.skel.h`.
- Risks/study notes: no host-side detail beyond suite execution.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/metadata.c`
- Purpose: validates BPF metadata exposure through skeleton rodata maps and whether the program already holds a reference to that map.
- Important symbols/config: `prog_holds_map()` inspects `bpf_prog_info.nr_map_ids` and compares against the rodata map’s ID; `test_metadata_unused()` and `test_metadata_used()` assert visible metadata values (`"foo"/1` vs `"bar"/2`) and that rebinding the rodata map with `bpf_prog_bind_map()` succeeds.
- Dependencies/integration: uses `metadata_unused.skel.h`, `metadata_used.skel.h`, and raw prog/map info syscalls.
- Risks/study notes: demonstrates that metadata can be inspected in userspace independent of whether the BPF program materially uses it; the naming suggests compiler/linker metadata-elision behavior is under test.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/migrate_reuseport.c`
- Purpose: comprehensive reuseport child-socket migration test matrix across IPv4/IPv6 and multiple TCP request states (`ESTABLISHED`, `SYN_RECV`, `NEW_SYN_RECV`).
- Important symbols/config: `test_cases[]` encode family/state/drop-ack/fastopen/timer-expiry variants; `start_servers()` creates a 5-socket reuseport group and attaches `migrate_reuseport` BPF; `update_maps()` populates `reuseport_map` and `migrate_map`; `migrate_dance()` forces listener shutdown/relisten to move queued requests; `count_requests()` verifies all `NR_CLIENTS` are accepted and BPF counters match.
- Dependencies/integration: uses `test_migrate_reuseport.skel.h`, XDP attach on loopback to drop ACKs, `TCP_FASTOPEN`, epoll, and live client/server traffic.
- Risks/study notes: one of the most stateful tests in the set; many branches depend on Linux TCP internal migration points. The comments are the main roadmap for understanding the scenario choreography.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/missed.c`
- Purpose: validates “missed”/recursion accounting for kprobes, kprobe.multi, and tracepoint programs when nested execution is suppressed.
- Important symbols/config: `test_missed_perf_kprobe()` reads `bpf_link_info.perf_event.kprobe.missed`; `get_missed_count()` reads `bpf_prog_info.recursion_misses`; other tests trigger a program and assert specific miss counts on attached probes.
- Dependencies/integration: uses three skeletons for different recursion scenarios and `bpf_prog_test_run_opts()` to trigger the paths.
- Risks/study notes: excellent study file for the distinction between perf-event kprobe “missed” counts and generic `recursion_misses` in prog info.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mmap.c`
- Purpose: exhaustive mmap lifecycle test for BPF maps and skeleton `.bss`, including protections, freezing, advanced remapping, and map lifetime while mmapped.
- Important symbols/config: rounds sizes to page boundaries; mmaps `bss` and a data map, validates shared visibility with skeleton memory and raw map syscalls, tests `bpf_map_freeze()` failure/success depending on writable mappings, exercises `mprotect()`, `MAP_FIXED`, unmap/remap patterns, and finally proves map lifetime via `bpf_map_get_fd_by_id()` while an mmap still exists.
- Dependencies/integration: uses `test_mmap.skel.h`, Linux `mmap/mprotect/munmap`, map info syscalls, and an attached BPF program that updates map slots from `.bss`.
- Risks/study notes: dense but high-value reference for map mmap semantics; many assertions are about VM/refcount behavior rather than packet/BPF logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/modify_return.c`
- Purpose: tests fmod_ret-style return modification, side effects, and companion fentry/fexit observation.
- Important symbols/config: `run_test()` writes `input_retval` and `test_pid` into `.bss`, attaches, test-runs `fmod_ret_test`, decodes returned packed value into `side_effect` and `ret` via `UPPER/LOWER`, and checks multiple `.bss` counters for both primary and secondary handlers.
- Dependencies/integration: uses `modify_return.skel.h` and `bpf_prog_test_run_opts()` as the trigger.
- Risks/study notes: clear example of validating both modified return path and hook-chain execution ordering with minimal host logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_attach.c`
- Purpose: tests attaching many tracing/raw-tracepoint programs to a kernel module (`bpf_testmod`), including writable raw tracepoints and detach/unload interactions.
- Important symbols/config: `read_tests[]` and `detach_tests[]`; `test_module_attach_prog()` selectively autoloads one program, optionally overrides attach target, loads/attaches, triggers module read/write helpers, and checks `.bss->sz`/`retval`; `test_module_attach_writable()` validates writable raw-tp input/output mutation; `test_module_attach_detach()` ensures link attachment holds a module reference preventing unload.
- Dependencies/integration: depends on `test_module_attach.skel.h`, `testing_helpers.h`, and the `bpf_testmod` kernel module plus its exported test file/helper functions.
- Risks/study notes: environment-dependent on `bpf_testmod`; good study target for module-BTF attach targets and how link lifetime pins module residency.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_fentry_shadow.c`
- Purpose: regression test for resolving shadowed function names correctly between vmlinux BTF and module BTF when creating fentry trampolines.
- Important symbols/config: `get_bpf_testmod_btf_fd()` iterates BTF objects until it finds name `bpf_testmod`; the test looks up `bpf_fentry_shadow_test` in both vmlinux and module BTF, loads two identical tracing programs with distinct `attach_btf_id`/`attach_btf_obj_fd`, and ensures both links can coexist.
- Dependencies/integration: uses raw `bpf_prog_load()` with tiny instruction array, vmlinux BTF plus module BTF, and `bpf_link_create()`.
- Risks/study notes: narrow but important ABI test around symbol shadowing and trampoline address resolution.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mptcp.c`
- Purpose: multi-part MPTCP suite covering sockops socket storage, “mptcpify” socket conversion, subflow hooks, and sockmap behavior with fallback/non-fallback connections.
- Important symbols/config: `verify_tsk()` vs `verify_msk()` inspect `mptcp_storage`; `test_base()` contrasts plain TCP and MPTCP servers; `test_mptcpify()` verifies a normal TCP connect becomes MPTCP and checks `MPTCP_INFO`; `test_subflow()` sets up endpoints and checks subflow-related mark/congestion-control behavior; `test_mptcp_sockmap()` validates fallback redirect and rejection of actual MPTCP sockets in sockmap updates.
- Dependencies/integration: heavy use of network namespaces, cgroups, MPTCP socket constants, multiple skeletons (`mptcp_sock`, `mptcpify`, `mptcp_subflow`, `mptcp_sockmap`), and real socket traffic.
- Risks/study notes: broad integration suite with namespace and kernel-feature dependencies; good file to study MPTCP-related BPF hook surfaces and where MPTCP sockets are intentionally unsupported.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/nested_trust.c`
- Purpose: dispatches nested-trust verifier/runtime suites, plus nested-acquire tests when `testmod` is available.
- Important symbols/config: `RUN_TESTS(nested_trust_success)`, `RUN_TESTS(nested_trust_failure)`, conditional `RUN_TESTS(nested_acquire)`.
- Dependencies/integration: entirely skeleton-driven apart from the `env.has_testmod` gate.
- Risks/study notes: no host logic beyond suite composition.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/net_timestamping.c`
- Purpose: validates BPF-assisted socket timestamping and coexistence with userspace `SO_TIMESTAMPING` on IPv4/IPv6 TCP sockets.
- Important symbols/config: parses `MSG_ERRQUEUE` control messages in `test_recv_errmsg_cmsg()`, checks timestamp ordering and `tskey` progression via `validate_key()`/`validate_timestamp()`, and asserts BPF `.bss` counters (`nr_active`, `nr_snd`, `nr_sched`, `nr_txsw`, `nr_ack`).
- Dependencies/integration: uses `net_timestamping.skel.h`, cgroup attach, netns setup, `SO_TIMESTAMPING` options (`TX_SCHED`, `TX_SOFTWARE`, `TX_ACK`), and loopback TCP traffic.
- Risks/study notes: combines kernel-generated ancillary data parsing with BPF-side counters; the timestamp-key progression logic is worth studying if learning socket timestamp errqueue layout.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netcnt.c`
- Purpose: tests cgroup-local and percpu network byte/packet accounting under IPv6 ping load.
- Important symbols/config: attaches `bpf_nextcnt` to a cgroup, pings `::1` 10,000 times, reads both shared `netcnt` and `percpu_netcnt`, and checks aggregate packets/bytes with an allowance for per-CPU cached packets bounded by `MAX_PERCPU_PACKETS`.
- Dependencies/integration: uses `netcnt_prog.skel.h`, `netcnt_common.h`, cgroups, and a shell `ping` command.
- Risks/study notes: aggregation logic intentionally tolerates in-flight per-CPU cache; useful example of validating approximate-but-bounded accounting semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netfilter_link_attach.c`
- Purpose: exercises `bpf_program__attach_netfilter()` argument validation, successful link creation, duplicate attach rejection, destroy/reattach, and link-info introspection.
- Important symbols/config: `nf_hook_link_tests[]` encodes valid/invalid PF/hook/priority/flags combinations; `verify_netfilter_link_info()` checks `bpf_link_info.netfilter.*`.
- Dependencies/integration: uses `test_netfilter_link_attach.skel.h`, netfilter constants, and libbpf netfilter attach options.
- Risks/study notes: host-side contract is mostly about API validation and metadata reflection, not packet filtering behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netns_cookie.c`
- Purpose: validates retrieval of network-namespace cookies from several BPF hook types and cross-checks them with socket `SO_NETNS_COOKIE`.
- Important symbols/config: attaches sockops, sk_msg verdict, TCX ingress on loopback, and cgroup_skb programs; after one IPv6 send, compares cookie values recorded in maps and `.bss` against `getsockopt(SO_NETNS_COOKIE)`.
- Dependencies/integration: uses `netns_cookie_prog.skel.h`, cgroups, socket maps, TCX attach/detach via `bpf_prog_attach_opts()`/`detach_opts()`, and real socket traffic.
- Risks/study notes: good cross-hook consistency test; the cleanup path explicitly detaches TCX, which matters for stateful attach styles.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ns_current_pid_tgid.c`
- Purpose: verifies `bpf_get_ns_current_pid_tgid`-style behavior across root and new PID namespaces for tracepoint, cgroup bind, and sk_msg contexts.
- Important symbols/config: `get_pid_tgid()` records current tid/tgid and the pid-namespace device/inode into `.bss`; `test_ns_current_pid_tgid_new_ns()` uses `clone(CLONE_NEWPID)` so the child becomes PID 1 in a new namespace; per-context helpers autoload only one program and assert `.bss->user_pid/user_tgid`.
- Dependencies/integration: uses `test_ns_current_pid_tgid.skel.h`, clone/wait, cgroup helpers, network helpers, and map/socket setup for sk_msg.
- Risks/study notes: namespace-sensitive and context-specific; the file is a clean reference for passing namespace identity into BPF through `.bss` before attaching.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/obj_name.c`
- Purpose: low-level syscall test for BPF object name validation on program load and map create.
- Important symbols/config: `tests[]` enumerates accepted/rejected names, including empty, max-length, overlong, and newline-containing names; directly populates `union bpf_attr.prog_name` and `.map_name` before invoking `__NR_bpf`.
- Dependencies/integration: uses raw syscalls and a trivial 2-insn program, with no libbpf skeleton involvement.
- Risks/study notes: useful ABI-level test because it bypasses libbpf validation and checks kernel syscall behavior directly.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/parse_tcp_hdr_opt.c`
- Purpose: validates parsing of custom TCP header options from an IPv6 packet, in both classic-pointer and dynptr implementations.
- Important symbols/config: static packed `pkt` contains 16 bytes of TCP options with a placeholder option kind overwritten from skeleton rodata (`tcp_hdr_opt_kind_tpr`); both tests run XDP program `xdp_ingress_v6` and assert `server_id == 0xBBBBBBBB`.
- Dependencies/integration: uses `test_parse_tcp_hdr_opt*.skel.h`, shared packet/header definitions from `test_tcp_hdr_options.h`, and `bpf_prog_test_run_opts()`.
- Risks/study notes: packet fixture is crafted very specifically; valuable side-by-side comparison point for pointer-based versus dynptr-based parsing.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pe_preserve_elems.c`
- Purpose: verifies whether perf-event array elements survive after the userspace map FD is closed, depending on map configuration.
- Important symbols/config: `test_one_map()` opens a software perf event, stores its FD in a map, runs a BPF reader program, closes both perf event FD and then the map FD, reruns the program, and expects success only when `has_share_pe` is true.
- Dependencies/integration: uses `test_pe_preserve_elems.skel.h`, `perf_event_open`, and `bpf_prog_test_run_opts()`.
- Risks/study notes: map-lifetime semantics are encoded in the two maps `array_1` vs `array_2`; useful for studying map flags/behavior around preserving internal perf-event refs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/percpu_alloc.c`
- Purpose: broad suite for percpu allocation semantics across arrays and cgroup local storage, failure cases, and new `BPF_F_CPU`/`BPF_F_ALL_CPUS` map-operation flags.
- Important symbols/config: `test_array()`/`test_array_sleepable()` and `test_cgrp_local_storage()` run programs that verify percpu field aggregation; `test_failure()` dispatches verifier failures; `test_percpu_map_op_cpu_flag()` exhaustively checks update/lookup/batch semantics for specified CPU versus all CPUs, expected `-ERANGE`/invalid-flag errors, and per-CPU data layout; non-percpu maps are checked to reject CPU flags.
- Dependencies/integration: uses three skeletons, cgroup helpers, batch map APIs, and dynamic map-type selection for percpu array/hash/LRU hash and cgroup storage.
- Risks/study notes: dense API-surface test with both runtime semantics and input-validation coverage; likely the best visible reference here for userspace semantics of `BPF_F_CPU` and `BPF_F_ALL_CPUS`.
