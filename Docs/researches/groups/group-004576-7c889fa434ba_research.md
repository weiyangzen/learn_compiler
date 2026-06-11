## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_count.c`
- Purpose: two minimal counter benchmarks that isolate atomic increment contention: `count-global` shares one counter across producers, `count-local` gives each producer its own slot and aggregates at measurement time.
- Important symbols: `count_global_ctx.hits`, `count_local_ctx.hits`, `count_local_setup()`, `count_*_producer()`, `count_*_measure()`, and exported `bench_count_global` / `bench_count_local`.
- Dependencies/integration: relies on `bench.h` for `struct bench`, `struct bench_res`, `env.producer_cnt`, and atomic helpers; plugs into the generic selftest bench runner via the two `const struct bench` descriptors.
- Risks/study notes: the producer loops are intentionally infinite and busy-spin; the comparison mostly measures cache-line contention vs per-thread aggregation overhead, not real work. `count-local` allocates based on producer count and exits hard on OOM.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_htab_mem.c`
- Purpose: benchmarks BPF hash-map memory behavior under different update/delete patterns, and reports both per-producer throughput and cgroup memory consumption.
- Important symbols: `struct htab_mem_use_case`, `use_cases[]`, CLI args (`--value-size`, `--use-case`, `--preallocated`), `htab_mem_setup()`, barrier helpers, `htab_mem_producer()`, `htab_mem_measure()`, and `bench_htab_mem`.
- Dependencies/integration: uses `htab_mem_bench.skel.h` to open/load/attach specific BPF programs by name, `cgroup_helpers.h` to isolate and inspect memory via `memory.current` / `memory.peak`, and `bpf_util.h` / libbpf map mutation APIs to tune value size, max entries, and preallocation flags before load.
- Risks/study notes: synchronization for `add_del_on_diff_cpu` depends on an even producer count and per-pair barriers. Cleanup is explicit but only on setup failure or final reporting; the benchmark is tightly coupled to expected BPF program names in the skeleton.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage.c`
- Purpose: compares task-local storage lookup behavior against a hashmap control, with sequential vs interleaved access patterns intended to expose cache/list behavior cliffs.
- Important symbols: CLI args `nr_maps` and `hashmap_nr_keys_used`, limits `MAX_NR_MAPS` / `HASHMAP_SZ`, `prepopulate_hashmap()`, shared `__setup()`, three setup variants, `measure()`, and the three exported `bench_local_storage_*` descriptors.
- Dependencies/integration: consumes `local_storage_bench.skel.h`, libbpf map-in-map creation APIs, BTF IDs from the inner map template, and the bench framework’s reporting hooks `local_storage_report_progress/final`.
- Risks/study notes: comments explicitly say constants must stay in sync with the BPF side. `__setup()` creates many inner maps and attaches one BPF program but does not retain attach links for teardown, so the benchmark assumes process-lifetime cleanup.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_create.c`
- Purpose: measures cost of creating BPF local storage objects on either sockets or tasks, in configurable batches.
- Important symbols: CLI args `--batch-size` and `--storage-type`, globals `storage_type`, `batch_sz`, `create_owner_errs`, per-thread buffers in `struct thread`, `sk_producer()`, `task_producer()`, and `bench_local_storage_create`.
- Dependencies/integration: uses `bench_local_storage_create.skel.h`; attaches either `socket_post_create` or `sched_process_fork` depending on storage type; counts BPF-side creations via `skel->bss->create_cnts`.
- Risks/study notes: socket mode repeatedly opens/closes UDP sockets; task mode repeatedly creates and joins pthreads. Memory allocated in `setup()` is per benchmark lifetime. Error accounting is split between userspace owner failures and BPF-side `create_errs`.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_rcu_tasks_trace.c`
- Purpose: stresses task-local-storage cleanup paths that depend on RCU Tasks Trace, while measuring grace-period latency and optional kernel-thread CPU ticks.
- Important symbols: CLI args `nr_procs` and `kthread_pid`, `MAX_SLEEP_PROCS`, `kthread_pid_ticks()`, `sleep_and_loop()`, `local_storage_tasks_trace_setup()`, `measure()`, and `bench_local_storage_tasks_trace`.
- Dependencies/integration: uses `local_storage_rcu_tasks_trace_bench.skel.h`, attaches three BPF programs (`get_local`, `pregp_step`, `postgp`), and optionally samples `/proc/<pid>/stat` for the RCU kthread.
- Risks/study notes: setup forks many long-lived sleeper processes and relies on `PR_SET_PDEATHSIG` to kill children if the runner dies. Report validity depends on `bss->unexpected` remaining false. There is also a small code smell: an extra `break;` in `parse_arg()` after `ARG_KTHREAD_PID`.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_lpm_trie_map.c`
- Purpose: benchmarks LPM trie lookup/update/delete/free behavior under several modes, including baseline/noop overhead and operations that require resetting map state between timed runs.
- Important symbols: CLI args `nr_entries`, `prefix_len`, `random`; setup helpers `attach_prog()`, `attach_prog_and_fill_map()`, `fill_map()`, `empty_map()`, `bench_reinit_map()`; mode selectors via `ctx.bench->bss->op`; and exported `bench_lpm_trie_*` entries.
- Dependencies/integration: uses `lpm_trie_bench.skel.h`, `lpm_trie_map.skel.h`, shared constants from `progs/lpm_trie.h`, libbpf batch map APIs, and `bpf_prog_test_run_opts()` to drive the BPF benchmark program from userspace.
- Risks/study notes: INSERT/DELETE/FREE throughput is normalized by measured in-kernel duration, not wall-clock iteration duration, because map reset/refill time is excluded. Validation does not cap `prefixlen` to the visible trie key width, and `(1UL << args.prefixlen)` becomes fragile for large values.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_rename.c`
- Purpose: measures userspace trigger overhead for writing `/proc/self/comm`, optionally with different BPF attachment mechanisms on the underlying kernel path.
- Important symbols: `ctx.skel`, `ctx.hits`, `ctx.fd`, `setup_ctx()`, `attach_bpf()`, six setup variants (`base`, `kprobe`, `kretprobe`, `rawtp`, `fentry`, `fexit`), and corresponding `bench_rename_*` descriptors.
- Dependencies/integration: uses `test_overhead.skel.h` and generic `hits_drops_report_*` helpers from the bench framework.
- Risks/study notes: only supports one producer and no consumers. It counts successful userspace writes, not BPF-side event counts, so it is primarily an overhead comparison harness.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_ringbufs.c`
- Purpose: compares ring buffer and perf buffer transport paths across libbpf consumers, custom consumers, sampled notifications, back-to-back triggering, overwrite mode, and producer-only benchmarks.
- Important symbols: argument block `args`, validation `bufs_validate()`, shared trigger `bufs_trigger_batch()`, ringbuf setup `ringbuf_setup_skeleton()`, custom ringbuf parser structures, perfbuf raw callback `perfbuf_process_sample_raw()`, and four exported benches `rb-libbpf`, `rb-custom`, `pb-libbpf`, `pb-custom`.
- Dependencies/integration: uses `ringbuf_bench.skel.h`, `perfbuf_bench.skel.h`, libbpf `ring_buffer__*` and `perf_buffer__*`, Linux perf/ring-buffer mmap layouts, and the bench framework’s producer/consumer thread model.
- Risks/study notes: custom consumers intentionally duplicate libbpf/internal kernel layout knowledge (`struct perf_buffer`, ringbuf header bits, mmap protocol), so they are sensitive to ABI/layout drift. Option validation forbids several unsupported combinations; overwrite mode currently only works for producer-only ringbuf benchmarking.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_sockmap.c`
- Purpose: benchmarks sockmap forwarding modes for RX (`BPF_SK_SKB_STREAM_VERDICT`) and TX (`BPF_SK_MSG_VERDICT`) paths using a four-socket topology and end-to-end byte verification.
- Important symbols: `enum SOCKMAP_ARG_FLAG`, RX/TX mode macros, `ctx` socket aliases (`c1/p1/c2/p2/sfd`), `create_sockets()`, `setup_rx_sockmap()`, `setup_tx_sockmap()`, `producer()`, `consumer()`, `measure()`, and `bench_sockmap`.
- Dependencies/integration: uses `bench_sockmap_prog.skel.h`, `bpf_util.h`, stream sockets, `sendfile()`, libbpf attach/map-update APIs, and bench-thread affinity requirements.
- Risks/study notes: requires exactly `-c 2 -p 1 -a`; consumer 1 is only used in the normal RX reserve-proxy path. `set_non_block()` is named as if it accepted “blocking”, but `true` actually sets `O_NONBLOCK`. Parsing uses GCC range-case syntax.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_strncmp.c`
- Purpose: compares two BPF string-compare implementations, one using a helper and one not, with configurable comparison length.
- Important symbols: `args.cmp_str_len`, `strncmp_parse_arg()`, `strncmp_setup()`, `strncmp_attach_prog()`, `strncmp_no_helper_setup()`, `strncmp_helper_setup()`, and exported `bench_strncmp_no_helper` / `bench_strncmp_helper`.
- Dependencies/integration: uses `strncmp_bench.skel.h`, fills both rodata (`target`, `cmp_str_len`) and bss (`str`) before load, and triggers the BPF side via `getpgid`.
- Risks/study notes: benchmark input is randomized at setup time, but then intentionally tweaked so `bss->str < rodata->target` near the end of the compared range. It supports no consumers and measures only BPF-side `hits`.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_trigger.c`
- Purpose: large trigger-overhead suite covering syscall counting, in-kernel batched driver execution, many kernel attachment types, many uprobe/uretprobe variants, and optional USDT cases.
- Important symbols: `args.batch_iters`, `ctx.driver_prog_fd`, `base_hits[MAX_BUCKETS]`, `inc_counter()`, `trigger_producer()` vs `trigger_producer_batch()`, `setup_ctx()/load_ctx()`, the various `trigger_*_setup()` and `usetup()` helpers, and the macro-generated `bench_trig_*` definitions.
- Dependencies/integration: uses `trigger_bench.skel.h`, `trace_helpers.h` / `bpf_util.h`, libbpf multi-kprobe/uprobe/USDT attach APIs, `bpf_prog_test_run_opts()` for mostly in-kernel looping, and `get_uprobe_offset()`/`bpf_get_ksyms()` from visible helper headers.
- Risks/study notes: there is a deliberate split between usermode counters and BPF-side counters to avoid measurement distortion. Multi-all modes depend on kallsyms filtering and are explicitly unsafe on some debug kernels. Several uprobe targets are arch-specific (`__x86_64__` gates nop5 and USDT cases).

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_xdp_lb.c`
- Purpose: self-validating XDP load-balancer benchmark that builds synthetic packets for many scenarios, populates maps, validates returned packets/counters, calibrates batch size, then reports timing statistics.
- Important symbols: `enum scenario_id`, `enum lru_miss_type`, `struct test_scenario`, `scenarios[]`, packet builders (`build_flow_key`, `build_l4`, `build_packet`, `build_expected_packet`), map populators (`populate_vip`, `create_per_cpu_lru_maps`, `populate_lru`, `populate_maps`), validators (`validate_counters`, `validate_scenario`), timing `ctx.timing`, and `bench_xdp_lb`.
- Dependencies/integration: uses `xdp_lb_bench.skel.h`, `xdp_lb_bench_common.h`, `bench_bpf_timing.h`, `bpf_util.h`, raw packet headers from Linux UAPI, `bpf_prog_test_run_opts()`, and several BPF maps exposed by the skeleton.
- Risks/study notes: this is more than a pure benchmark; it acts as a correctness harness before timing. It hard-fails if `bpf_num_possible_cpus() > BENCH_NR_CPUS`. Cold-LRU scenarios intentionally mutate state before validation to force exactly one miss, so setup order matters.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bloom_filter_map.sh`
- Purpose: shell driver that sweeps value size, thread count, hash count, and entry count for bloom-filter-map benchmarks, then compares hashmap variants with and without bloom filters.
- Important symbols: nested loops over `v`, `t`, `h`, `e`; `summarize`, `summarize_percentage`, and `summarize_total` from `run_common.sh`; `$RUN_BENCH`.
- Dependencies/integration: sources `./benchs/run_common.sh` and expects bench names like `bloom-lookup`, `bloom-update`, `bloom-false-positive`, `hashmap-without-bloom`, `hashmap-with-bloom`.
- Risks/study notes: this is a broad parameter sweep, so runtime can be large. It extracts meaning from the final summary line format emitted by the bench binary.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_hashmap_full_update.sh`
- Purpose: minimal wrapper that runs `bpf-hashmap-full-update` with producer count set to “CPU count minus one”.
- Important symbols: `nr_threads=\`expr ...\``, `$RUN_BENCH -p $nr_threads bpf-hashmap-full-update`.
- Dependencies/integration: sources `run_common.sh` for `RUN_BENCH`.
- Risks/study notes: CPU counting parses `/proc/cpuinfo`, so it is Linux-specific and slightly brittle. There is no extra formatting beyond printing the raw benchmark summary.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_loop.sh`
- Purpose: sweeps thread count and loop count for the `bpf-loop` benchmark and prints throughput/latency summaries.
- Important symbols: nested loops over producers `t` and `nr_loops` `i`, `subtitle`, `summarize_ops`.
- Dependencies/integration: sources `run_common.sh`; expects bench summary lines that match the regexes in `ops()`.
- Risks/study notes: this is a reporting harness only; all semantics live in the underlying benchmark and summary parser.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_htab_mem.sh`
- Purpose: wrapper around `htab-mem` that reformats the benchmark’s summary into per-producer throughput plus average/peak memory.
- Important symbols: parsing helpers `htab_mem()`, `summarize_htab_mem()`, `htab_mem_bench()`, and runs for the three named use cases with and without `--preallocated`.
- Dependencies/integration: sources `run_common.sh`, assumes summary fields `per-prod-op`, `memory usage`, and `peak memory usage` exist in the final line.
- Risks/study notes: the header typo `normal bpf ma` is present in the script output. Parsing is regex-based and tightly coupled to exact benchmark print formatting.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage.sh`
- Purpose: runs the local-storage cache benchmarks across selected hashmap key counts and local-storage map counts.
- Important symbols: “Hashmap Control” and “Local Storage” sections, `summarize_local_storage`, direct `./bench` invocations rather than `$RUN_BENCH`.
- Dependencies/integration: sources `run_common.sh` only for formatting helpers.
- Risks/study notes: because it calls `./bench` directly, warmup/duration defaults may differ from the `RUN_BENCH` convention used elsewhere.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage_rcu_tasks_trace.sh`
- Purpose: finds `rcu_tasks_trace_kthread` by name and launches the long-running `local-storage-tasks-trace` benchmark with fixed process count and quiet mode.
- Important symbols: `pgrep rcu_tasks_trace_kthread`, `./bench --nr_procs 15000 --kthread_pid ... -d 600 --quiet`.
- Dependencies/integration: depends on the kernel thread being named exactly as expected and on `./bench` in the current directory.
- Risks/study notes: if `pgrep` finds multiple PIDs, shell word-splitting could cause surprising behavior. The script does not source `run_common.sh`; it is a one-off launcher.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_rename.sh`
- Purpose: quick comparative runner for the rename trigger benchmarks across six attachment modes.
- Important symbols: loop over `base kprobe kretprobe rawtp fentry fexit`, `sudo ./bench -w2 -d5 -a rename-$i`, and tail/cut-based summary extraction.
- Dependencies/integration: assumes benchmark output format where the last line contains the desired summary before a `(` separator.
- Risks/study notes: formatting is intentionally crude and depends on exact spacing/field layout in the bench output.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_ringbufs.sh`
- Purpose: orchestrates many ringbuf/perfbuf benchmark modes: default, sampled, back-to-back, sample-rate sweeps, reserve-vs-output, same-CPU producer/consumer, multi-producer contention, and overwrite producer-only mode.
- Important symbols: `RUN_RB_BENCH="$RUN_BENCH -c1"`, repeated `summarize` calls, and loops over producer counts or batch/sample-rate values.
- Dependencies/integration: sources `run_common.sh`; bench names and CLI flags must match `bench_ringbufs.c`.
- Risks/study notes: because it mixes many incompatible operating modes, it depends heavily on the validation logic in `bench_ringbufs.c` to reject bad combinations.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_strncmp.sh`
- Purpose: sweeps compare-string lengths for both `strncmp` benchmark variants and prints formatted summaries.
- Important symbols: lengths `1 8 64 512 2048 4095`, benchmark suffixes `no-helper` and `helper`, `summarize`.
- Dependencies/integration: sources `run_common.sh`; expects bench names `strncmp-no-helper` and `strncmp-helper`.
- Risks/study notes: this is a pure driver with no validation of whether the chosen lengths remain valid if the BPF-side string buffer changes.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_trigger.sh`
- Purpose: default runner for kernel-side trigger benchmarks, with optional test-name override via command-line args and configurable producer count via `PROD_CNT`.
- Important symbols: `def_tests`, `tests=("$@")`, `p=${PROD_CNT:-1}`, `sudo ./bench -w2 -d5 -a -p$p trig-$t`.
- Dependencies/integration: expects benchmark names generated by `bench_trigger.c`.
- Risks/study notes: summary extraction again depends on exact last-line formatting and cuts away text mechanically.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_uprobes.sh`
- Purpose: batch runner for syscall/usermode count plus uprobe/uretprobe/USDT variants.
- Important symbols: brace-expanded test list `{uprobe,uretprobe}-{nop,push,ret,nop5}`, `usdt-nop`, `usdt-nop5`, and the same tail/cut parsing pattern as other wrappers.
- Dependencies/integration: assumes the corresponding `trig-*` benches are built and available.
- Risks/study notes: `nop5` and USDT variants are only present on x86_64 in the benchmark source, so portability is limited.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_xdp_lb.sh`
- Purpose: structured reporter for `xdp-lb` scenarios that prints a table of `p50`, `stddev`, and `p99` from machine-readable benchmark output.
- Important symbols: `RUN="sudo ./bench -q -w${WARMUP} -a xdp-lb --machine-readable"`, `group_header()`, `rval()`, `run_scenario()`, and the scenario groups.
- Dependencies/integration: sources `run_common.sh`; depends on `bench_xdp_lb.c` emitting a `RESULT ...` line with named fields like `median`, `stddev`, and `p99`.
- Risks/study notes: failures are reported as `ERR` rows instead of aborting the whole run, which is useful for sweeps but can mask partial breakage if logs are ignored.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_common.sh`
- Purpose: shared shell formatting/parsing library for benchmark wrappers.
- Important symbols: `RUN_BENCH="sudo ./bench -w3 -d10 -a"`, output helpers (`header`, `subtitle`), regex extractors (`hits`, `drops`, `percentage`, `ops`, `local_storage`, `total`), and summarizers built on final-line parsing.
- Dependencies/integration: all sibling run scripts assume these regexes match the bench binary’s final summary format.
- Risks/study notes: parsing is fragile by design; any benchmark print-format change can silently break wrapper output.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_alloc.h`
- Purpose: simple arena-backed page-fragment allocator for BPF programs, with per-CPU current page and offset state.
- Important symbols: `page_frag_cur_page[]`, `page_frag_cur_offset[]`, `bpf_alloc()`, `bpf_free()`, `round_up()`, and use of `bpf_arena_alloc_pages()` / `bpf_arena_free_pages()`.
- Dependencies/integration: depends on `bpf_arena_common.h` for address-space annotations, page size, the global `arena` map symbol, and cast helpers.
- Risks/study notes: allocation granularity is sub-page but free granularity is whole-page reference counting via the trailing 8 bytes. There is no validation that `bpf_free()` is called on an address from this allocator or from the same CPU’s current page.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_htab.h`
- Purpose: minimal arena-backed hash table built from arena lists and the page-fragment allocator.
- Important symbols: `struct htab_bucket`, `struct htab`, `struct hashtab_elem`, `__select_bucket()`, `lookup_elem_raw()`, weak APIs `htab_lookup_elem()` / `htab_update_elem()`, and `htab_init()`.
- Dependencies/integration: depends on `bpf_arena_alloc.h` and `bpf_arena_list.h`; uses the global `arena` map and address-space cast helpers.
- Risks/study notes: `htab_hash()` is the identity function, so this is intentionally simple rather than robust hashing. `htab_init()` hardcodes a two-page bucket array and assumes bucket count is power-of-two so masking works.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_list.h`
- Purpose: intrusive singly linked list primitives aware of the arena address space, plus a safe iteration macro that tolerates deletion.
- Important symbols: `arena_list_node_t`, `arena_list_head_t`, `list_entry[_safe]`, `list_for_each_entry`, `list_add_head()`, `__list_del()`, `list_del()`, and the poison constants.
- Dependencies/integration: depends on `bpf_arena_common.h` for `__arena`, `arena_container_of`, casts, and `WRITE_ONCE`; supplies no-op iterator stubs for non-BPF builds.
- Risks/study notes: this is low-level infrastructure with manual cast switching between “kernel” and “user” address spaces. Correctness depends on the macros being used with properly annotated arena pointers.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_strsearch.h`
- Purpose: arena-aware string helpers: a simple `strlen` and a non-recursive shell-style `glob_match`.
- Important symbols: `bpf_arena_strlen()`, `glob_match()`, backtracking state `back_pat` / `back_str`, character-class parsing, and `cond_break` hooks for verifier-friendly looping.
- Dependencies/integration: depends on `bpf_arena_common.h` for address-space annotations and `cond_break`.
- Risks/study notes: matching is intentionally quadratic in the worst case and does not special-case `/` or leading `.`. The implementation treats unmatched `[` as a literal, matching the comment.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_experimental.h`
- Purpose: large umbrella header exposing experimental BPF helpers, ksyms, assertion macros, address-space-cast support, preemption guards, iterator APIs, and interrupt-context helpers.
- Important symbols: convenience allocators `bpf_obj_new` / `bpf_percpu_obj_new`, exception machinery (`bpf_throw`, `__exception_cb`, `bpf_assert*`), compare/assert inline-asm macros, `bpf_guard_preempt()`, iterator ksym declarations, `bpf_addr_space_cast`, and context helpers such as `bpf_in_interrupt()`.
- Dependencies/integration: pulls in `vmlinux.h`, libbpf tracing/helper headers, `bpf_may_goto.h`, arch-specific kernel symbols, and many weak/experimental ksyms that may or may not exist at runtime.
- Risks/study notes: this file is ABI-sensitive and verifier-sensitive. Many paths are architecture-conditional and kernel-version-conditional. The inline asm helpers are powerful but brittle if the underlying instruction encoding or verifier expectations change.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_kfuncs.h`
- Purpose: declarations for BPF kfuncs not covered by the standard helper headers, especially dynptr, AF_UNIX address mutation, TCP reqsk assignment, keyring, and xattr helpers.
- Important symbols: `bpf_dynptr_from_*`, `bpf_dynptr_slice[_rdwr]`, `bpf_dynptr_adjust/clone`, `bpf_sock_addr_set_sun_path`, `bpf_sk_assign_tcp_reqsk`, `bpf_rdonly_cast`, key lookup/verify functions, and dentry xattr getters/setters.
- Dependencies/integration: intended for BPF C programs; most declarations are `__ksym` and many are `__weak`, so availability is kernel-dependent.
- Risks/study notes: this is purely a declaration surface. Callers must still handle verifier rules and runtime absence of weak kfuncs.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_legacy.h`
- Purpose: compatibility wrappers for classic packet-access builtins (`BPF_LD_ABS` / `BPF_LD_IND`) across GCC and Clang.
- Important symbols: `load_byte`, `load_half`, `load_word`.
- Dependencies/integration: GCC path maps to `__builtin_bpf_*`; Clang path declares LLVM builtins by asm name.
- Risks/study notes: intentionally tiny, but compiler-dependent. The skb argument is ignored in the GCC builtin mapping.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_rand.h`
- Purpose: test-side pseudo-random helpers for generating masked 64-bit values with varied bit patterns.
- Important symbols: `bpf_rand_mask()`, generated `bpf_rand_u{8..64}()`, `bpf_semi_rand_init()`, and `bpf_semi_rand_get()` with its 39-case pattern switch.
- Dependencies/integration: standard C `rand()/srand()/time()` only; this is userspace support code, not BPF-runtime randomness.
- Risks/study notes: randomness quality is intentionally weak and shape-biased toward verifier-interesting edge patterns rather than uniform distribution.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_sockopt_helpers.h`
- Purpose: tiny helper that checks whether a given BPF program context can call `bpf_getsockopt()` and `bpf_setsockopt()` on socket priority.
- Important symbols: `get_set_sk_priority(void *ctx)`.
- Dependencies/integration: includes `bpf_helpers.h` and `sys/socket.h`; intended to be compiled into BPF programs.
- Risks/study notes: it returns boolean-style success/failure and is only a capability probe, not a general sockopt wrapper.

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_util.h`
- Purpose: common userspace helpers used throughout the selftests: CPU count detection, `strscpy`, percpu-value declarations, array/offset macros, and `sys_gettid`.
- Important symbols: `bpf_num_possible_cpus()`, `sized_strscpy()` and the variadic `strscpy` macro, `BPF_DECLARE_PERCPU`, `bpf_percpu`, `ARRAY_SIZE`, `offsetofend`, `sys_gettid()`.
- Dependencies/integration: depends on libbpf for `libbpf_num_possible_cpus()` and on `linux/args.h` for the variadic macro plumbing.
- Risks/study notes: `bpf_num_possible_cpus()` exits the process on failure rather than propagating an error. The header explicitly poisons plain `gettid` to force call sites onto `sys_gettid()`.

## `sources/bpf-next/tools/testing/selftests/bpf/bpftool_helpers.c`
- Purpose: helper implementation for locating a usable `bpftool` binary and running bpftool commands, optionally capturing stdout.
- Important symbols: `detect_bpftool_path()`, `run_command()`, cached `bpftool_path`, `run_bpftool_command()`, `get_bpftool_command_output()`.
- Dependencies/integration: uses `bpf_util.h` for `strscpy`, standard `access()`, `popen()`, and the paired header `bpftool_helpers.h`.
- Risks/study notes: command construction is shell-string based, so callers should treat arguments as trusted input. Output capture uses a single `fread()` without explicit NUL termination management beyond caller-provided buffers.

## `sources/bpf-next/tools/testing/selftests/bpf/bpftool_helpers.h`
- Purpose: declaration header for the bpftool helper functions and a max command-length constant.
- Important symbols: `MAX_BPFTOOL_CMD_LEN`, `run_bpftool_command()`, `get_bpftool_command_output()`.
- Dependencies/integration: paired with `bpftool_helpers.c`.
- Risks/study notes: simple API; the header itself does not expose the shell-execution caveat from the implementation.

## `sources/bpf-next/tools/testing/selftests/bpf/btf_helpers.c`
- Purpose: BTF inspection utilities that dump raw type metadata, dump C-like type renderings, and validate raw dumps against expected strings.
- Important symbols: kind/linkage/name string helpers, `fprintf_btf_type_raw()`, static-buffer helpers `btf_type_raw_dump()` and `btf_type_c_dump()`, `btf_validate_raw()`, and `btf_dump_printf()`.
- Dependencies/integration: uses libbpf BTF APIs and `test_progs.h` assertion helpers.
- Risks/study notes: both dump helpers return pointers into static buffers that are overwritten on subsequent calls. Raw-dump coverage is explicit and manual across each BTF kind.

## `sources/bpf-next/tools/testing/selftests/bpf/btf_helpers.h`
- Purpose: public interface for the BTF helper utilities plus a convenience `VALIDATE_RAW_BTF` macro.
- Important symbols: declarations for `fprintf_btf_type_raw`, `btf_type_raw_dump`, `btf_validate_raw`, `btf_type_c_dump`, and `VALIDATE_RAW_BTF`.
- Dependencies/integration: paired with `btf_helpers.c`.
- Risks/study notes: `VALIDATE_RAW_BTF` expands into an array literal of expected strings, so it is most suitable for small fixed test cases.

## `sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.c`
- Purpose: userspace capability helpers to temporarily enable or disable effective capabilities without depending on libcap headers/libraries.
- Important symbols: direct declarations of `capget()` / `capset()`, `cap_enable_effective()`, `cap_disable_effective()`.
- Dependencies/integration: uses Linux capability structs from `cap_helpers.h`.
- Risks/study notes: only the effective set is manipulated; permitted/inheritable sets are untouched. Old effective masks can optionally be returned for restoration by caller code.

## `sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.h`
- Purpose: capability helper declarations plus fallback definitions for `CAP_PERFMON` and `CAP_BPF`.
- Important symbols: `CAP_PERFMON`, `CAP_BPF`, and the two helper declarations.
- Dependencies/integration: paired with `cap_helpers.c`.
- Risks/study notes: small compatibility header for older kernel/libc environments.

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_getset_retval_hooks.h`
- Purpose: declarative list of cgroup/socket hook sites for some external `BPF_RETVAL_HOOK` macro expansion.
- Important symbols: one macro invocation per hook, e.g. `ingress`, `sock_create`, `bind4`, `getsockopt`, `sock_release`.
- Dependencies/integration: this file only makes sense when included with `BPF_RETVAL_HOOK` predefined by another translation unit.
- Risks/study notes: it is effectively a data table encoded in preprocessor form; changing hook order or defaults affects all includers.

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.c`
- Purpose: substantial userspace support library for creating isolated cgroup test environments, joining/removing cgroups, enabling controllers, manipulating cgroup files/xattrs, and handling both cgroup v2 and `net_cls` cgroup v1 workflows.
- Important symbols: mount/workdir path macros, `setup_cgroup_environment()`, `cleanup_cgroup_environment()`, `enable_controllers()`, `write_cgroup_file*()`, `join_*()`, `create_and_get_cgroup()`, `get_cgroup_id()`, `cgroup_setup_and_join()`, `setup_classid_environment()`, `set_classid()`, `join_classid()`, and `get_cgroup1_hierarchy_id()`.
- Dependencies/integration: depends on `cgroup_helpers.h`, `bpf_util.h`, Linux namespace/mount/cgroup syscalls, `nftw()`, and `/proc/self/cgroup` parsing.
- Risks/study notes: comments mention creating both mount and cgroup namespaces, but the visible code only unshares the mount namespace. Cleanup can fail if processes linger. `get_cgroup1_hierarchy_id()` has a suspicious inner multi-controller comparison using `c` instead of `c3`, which is worth verifying if this path matters.

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_helpers.h`
- Purpose: public header for the cgroup helper library, plus a `log_err` macro that prefixes file/line/errno.
- Important symbols: declarations for all cgroup v1/v2 helpers and `clean_errno()` / `log_err()`.
- Dependencies/integration: paired with `cgroup_helpers.c`.
- Risks/study notes: the API assumes Linux-specific cgroup and namespace semantics throughout.

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_iter_memcg.h`
- Purpose: tiny shared schema describing selected memory-cgroup counters for tests/iterators.
- Important symbols: `struct memcg_query` with `nr_anon_mapped`, `nr_shmem`, `nr_file_pages`, `nr_file_mapped`, `pgfault`.
- Dependencies/integration: intended as a common layout between userspace and BPF/test code.
- Risks/study notes: comment says it only includes “some” node/vm stats, so readers should not treat it as exhaustive.

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_tcp_skb.h`
- Purpose: defines a socket state-machine enum used to track TCP message flow in cgroup skb tests.
- Important symbols: states from `INIT` through `TIME_WAIT`, including split states like `SYN_RECV_SENDING_SYN_ACK` and `CLOSE_WAIT_SENDING_ACK`.
- Dependencies/integration: shared header for tests needing these state IDs.
- Risks/study notes: comments explicitly document that this is not a pure RFC 9293 state machine; it is modified to model outbound message tracking.

## `sources/bpf-next/tools/testing/selftests/bpf/disasm.c`
- Purpose: text disassembler/pretty-printer for eBPF instructions, including helpers, pseudo-calls, atomic ops, special mov forms, and address-space casts.
- Important symbols: opcode string tables, `func_id_name()`, `print_bpf_insn()`, helpers like `is_sdiv_smod()`, `is_movsx()`, `is_addr_space_cast()`, and special cases for load/store/jump/call classes.
- Dependencies/integration: pairs with `disasm.h`; uses Linux BPF UAPI opcodes and optional callback hooks for symbol/imm resolution.
- Risks/study notes: correctness is tightly coupled to kernel/UAPI encodings and internal conventions like `BPF_ADDR_PERCPU` or `BPF_ADDR_SPACE_CAST`. It assumes ldimm64 double-insn layout.

## `sources/bpf-next/tools/testing/selftests/bpf/disasm.h`
- Purpose: interface for the eBPF disassembler.
- Important symbols: public string tables `bpf_alu_string` / `bpf_class_string`, callback typedefs, `struct bpf_insn_cbs`, and `print_bpf_insn()`.
- Dependencies/integration: consumed by both kernel-style pretty-printing and userspace helper wrappers.
- Risks/study notes: callback API allows custom symbol/imm rendering, so behavior can vary by caller.

## `sources/bpf-next/tools/testing/selftests/bpf/disasm_helpers.c`
- Purpose: userspace wrapper that renders one instruction at a time into a compact string, reusing the common disassembler.
- Important symbols: `struct print_insn_context`, `print_insn_cb()`, `print_call_cb()`, `disasm_insn()`.
- Dependencies/integration: depends on `disasm.h`; translates kernel-style output like `"(85) call foo#10"` into shorter strings by stripping prefixes/suffixes.
- Risks/study notes: it advances by 2 instructions for `ldimm64`, so callers must pass well-formed programs.

## `sources/bpf-next/tools/testing/selftests/bpf/disasm_helpers.h`
- Purpose: declaration header for `disasm_insn()`.
- Important symbols: `struct bpf_insn *disasm_insn(struct bpf_insn *insn, char *buf, size_t buf_sz);`
- Dependencies/integration: paired with `disasm_helpers.c`.
- Risks/study notes: minimal API; caller manages iteration state and output buffer lifetime.

## `sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.c`
- Purpose: small CLI utility to attach or detach a BPF flow-dissector program and pin/unpin its object.
- Important symbols: global config vars `cfg_*`, `load_and_attach_program()`, `detach_program()`, `parse_opts()`, and `main()`.
- Dependencies/integration: uses `flow_dissector_load.h`, libbpf strict mode, `bpf_prog_attach()` / `bpf_prog_detach()`, and `bpf_object__pin()`.
- Risks/study notes: detach unpins by shelling out to `rm -r`, which is simple but crude. CLI enforces mutually exclusive attach/detach and requires both path and section name when attaching.

## `sources/bpf-next/tools/testing/selftests/bpf/flow_dissector_load.h`
- Purpose: inline helper for loading a flow-dissector BPF object, selecting the main program, and populating a prog-array map with the remaining programs.
- Important symbols: `bpf_flow_load()`, parameters `path`, `prog_name`, `map_name`, `keys_map_name`, and outputs `prog_fd`, `keys_fd`.
- Dependencies/integration: uses libbpf/test helper APIs such as `bpf_prog_test_load()`, object traversal, and map updates.
- Risks/study notes: return codes are mostly plain `-1` on lookup failures, so error provenance is not very rich. The helper assumes the extra programs in the object should all be inserted into the jump table sequentially.

## `sources/bpf-next/tools/testing/selftests/bpf/generate_udp_fragments.py`
- Purpose: generates a C header containing IPv4 and IPv6 fragmented UDP packet byte arrays for defragmentation tests.
- Important symbols: shared constants (`VETH*`, ports, `MAGIC_MESSAGE`), `print_header()`, `print_frags()`, `main()`, Scapy packet construction and fragmentation, and output file `ip_check_defrag_frags.h`.
- Dependencies/integration: requires Scapy; comments note constants must stay in sync with `ip_check_defrag.c`.
- Risks/study notes: this is code generation, not runtime logic. The generated header should be regenerated after changes rather than edited manually.

## `sources/bpf-next/tools/testing/selftests/bpf/gnu/stubs.h`
- Purpose: dummy header to satisfy glibc `features.h` when building with `clang --target=bpf`.
- Important symbols: none beyond the comment.
- Dependencies/integration: build-time include hack only.
- Risks/study notes: intentionally empty.

## `sources/bpf-next/tools/testing/selftests/bpf/ima_setup.sh`
- Purpose: helper script for IMA-related tests that can set up a loopback filesystem, install/load IMA policy, run/modify/restore the test binary, and clean up.
- Important symbols: actions `setup|cleanup|run|modify-bin|restore-bin|load-policy`, `ensure_mount_securityfs()`, IMA policy file path, loop-device/mount-image workflow, and verbose logging via a temp log file.
- Dependencies/integration: depends on `dd`, `losetup`, `mkfs.ext2`, `mount`, `blkid`, securityfs, and `/sys/kernel/security/ima/policy`.
- Risks/study notes: this is privileged/destructive test setup. Cleanup and policy writes assume direct control over loop devices and the host IMA policy. Shell quoting is minimal.

## `sources/bpf-next/tools/testing/selftests/bpf/io_helpers.c`
- Purpose: small read helper that waits for readability with a timeout before calling `read()`.
- Important symbols: `read_with_timeout()`, `select()`, `FD_SET`, microsecond timeout split into `struct timeval`.
- Dependencies/integration: paired with `io_helpers.h`.
- Risks/study notes: returns `-EAGAIN` on timeout, unlike `read(2)` semantics. It does not handle EINTR specially.

## `sources/bpf-next/tools/testing/selftests/bpf/io_helpers.h`
- Purpose: declaration header for timed reads.
- Important symbols: `read_with_timeout(int fd, char *buf, size_t count, long usec)`.
- Dependencies/integration: paired with `io_helpers.c`.
- Risks/study notes: comment documents the nonstandard `-EAGAIN` timeout behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/ip_check_defrag_frags.h`
- Purpose: generated test data header containing serialized IPv4 and IPv6 UDP fragments.
- Important symbols: arrays `frag_0..frag_2` and `frag6_0..frag6_2`.
- Dependencies/integration: generated by `generate_udp_fragments.py`; consumed by defragmentation tests.
- Risks/study notes: marked “DO NOT EDIT”; any manual edits would be overwritten by regeneration.

## `sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.c`
- Purpose: optional LLVM-backed helper to disassemble JITed native code for a loaded BPF program.
- Important symbols: `get_jited_program_text()`, `disasm_one_func()`, `lookup_symbol()`, local-label tracking structs, `HAVE_LLVM_SUPPORT` split, and use of `bpf_prog_get_info_by_fd()` to fetch JITed image and function lengths.
- Dependencies/integration: depends on LLVM C disassembler APIs when available, libbpf/test helpers, and `jit_disasm_helpers.h`.
- Risks/study notes: label handling is intentionally capped (`MAX_LOCAL_LABELS 32`). Without LLVM support it returns `-EOPNOTSUPP`. Output is rendered through `fmemopen()` into caller buffers.

## `sources/bpf-next/tools/testing/selftests/bpf/jit_disasm_helpers.h`
- Purpose: declaration header for JIT disassembly support.
- Important symbols: `get_jited_program_text(int fd, char *text, size_t text_sz)`.
- Dependencies/integration: paired with `jit_disasm_helpers.c`.
- Risks/study notes: API assumes caller already has a program FD and enough output space.

## `sources/bpf-next/tools/testing/selftests/bpf/json_writer.c`
- Purpose: streaming JSON writer that manages commas, nesting, pretty-printing, and basic JSON scalar/collection emission.
- Important symbols: opaque `struct json_writer`, internal helpers `jsonw_indent/eol/eor/puts/begin/end`, public APIs `jsonw_new/destroy/pretty/reset/name/start_* / end_*`, and typed field/value writers.
- Dependencies/integration: paired with `json_writer.h`; pure userspace utility code.
- Risks/study notes: string escaping is limited to common C escapes and does not emit Unicode escapes. `jsonw_destroy()` asserts depth is zero, so unmatched object/array boundaries are programmer errors.

## `sources/bpf-next/tools/testing/selftests/bpf/json_writer.h`
- Purpose: public API for the JSON streaming writer.
- Important symbols: `json_writer_t`, constructor/destructor, pretty/reset, name/value emitters, typed field helpers, object/array boundaries.
- Dependencies/integration: paired with `json_writer.c`.
- Risks/study notes: declares `jsonw_float()` even though the implementation hides it under `#ifdef notused`; callers should stick to `jsonw_float_fmt()` if portability matters within this tree.

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/Makefile`
- Purpose: standalone build logic for libarena BPF objects, combined linked objects, and generated skeleton headers, including an ASAN-instrumented variant.
- Important symbols: defaults `CLANG`, `BPFTOOL`, `LDLIBS`, endianness detection for `--target=bpfel/bpfeb`, wildcard discovery of `src/*.bpf.c` and `selftests/*.bpf.c`, `ASAN_FLAGS`, `BPF_CFLAGS`, `libarena*.skel.h` and `libarena*.bpf.o` rules.
- Dependencies/integration: expects libbpf headers/tools, the parent BPF selftests tree, and a usable `bpftool`.
- Risks/study notes: source discovery is wildcard-based, so adding/removing files changes the build product set automatically. The standalone defaults are convenient but make environment assumptions explicit.

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_arena_common.h`
- Purpose: foundational address-space and arena-allocation compatibility header shared by BPF and userspace builds.
- Important symbols: `__arena`, `__arena_global`, `cast_kern`, `cast_user`, `arena_container_of`, `arena_base()`, weak declarations for `bpf_arena_alloc_pages/reserve_pages/free_pages`, and the userspace fallback `arena[1]`.
- Dependencies/integration: used by the other arena headers; behavior changes sharply under `__BPF__` and depending on `__BPF_FEATURE_ADDR_SPACE_CAST`.
- Risks/study notes: address-space annotations and cast behavior are central to correctness. When the compiler lacks direct address-space-cast support, the header falls back to inline-asm-based casts via `bpf_addr_space_cast`.


