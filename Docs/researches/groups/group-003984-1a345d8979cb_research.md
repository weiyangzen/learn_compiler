## `sources/bpf-next/lib/test_maple_tree.c`
Purpose: large self-test module for `linux/maple_tree.h`, exercising basic CRUD, range operations, gap search/allocation, iterator state machines, duplication/forking, and many historical regression cases.

Important symbols/configuration: `MT_BUG_ON` is redefined to count pass/run totals when `CONFIG_DEBUG_MAPLE_TREE` is off; `MAPLE_32BIT` gates expectations by node slot count; many helpers wrap `mtree_*` and `mas_*` APIs (`check_seq`, `check_ranges`, `check_find`, `check_state_handling`, `alloc_cyclic_testing`); optional `BENCH_*` macros switch from correctness tests to microbenchmarks.

Dependencies/integration: depends on Maple Tree core, XArray value encoding (`xa_mk_value`, `XA_ZERO_ENTRY`), RCU, rwsems, and module init/exit; `maple_tree_seed()` is the orchestration entrypoint and returns `-EINVAL` if any counted assertion fails.

Risks: this file encodes deep implementation expectations such as iterator status transitions (`ma_none`, `ma_overflow`, `ma_underflow`), node height changes, and hole-search semantics; many tests are architecture/config-sensitive (`CONFIG_64BIT`, `MAPLE_32BIT`), so failures can reflect ABI/config drift rather than simple logic bugs.

Study notes: treat it as an executable spec for Maple Tree semantics. The most valuable clusters are range overwrite/rebalance tests, `mas_*` state-transition tests, allocation-hole search (`mtree_alloc_range`, `mas_empty_area*`), and the long `check_fuzzer()` regression corpus documenting previously fixed corner cases.

## `sources/bpf-next/lib/test_memcat_p.c`
Purpose: focused unit test for `memcat_p()` from `lib/memcat_p.c`, validating concatenation of two NULL-terminated pointer arrays.

Important symbols/configuration: `struct test_struct` carries `num` and `magic`; `INPUT_MAX` defines source array length including terminator, and `EXPECT` encodes expected non-NULL output count. `test_memcat_p_init()` allocates/populates two input arrays, calls `memcat_p()`, and verifies total sum, magic integrity, output length, and ordering.

Dependencies/integration: uses slab helpers (`kzalloc_objs`, `kmalloc_obj`, `kfree`) and `linux/string.h`; implemented as a load-time module self-test that logs `"test passed"` on success.

Risks: cleanup paths are careful but dense; element-order verification assumes `memcat_p()` preserves exact source order and terminator handling; the test only covers the happy path, not malformed inputs or allocation-failure behavior inside `memcat_p()`.

Study notes: the strongest contract here is “concatenate two pointer vectors without cloning pointed-to objects.” The zero-sum `num` values are a cheap end-to-end integrity check that both source halves survived unchanged.

## `sources/bpf-next/lib/test_meminit.c`
Purpose: self-test for allocator initialization guarantees across page allocator, `kmalloc`, `vmalloc`, and slab caches, including constructor, `SLAB_TYPESAFE_BY_RCU`, `__GFP_ZERO`, and bulk allocation behavior.

Important symbols/configuration: garbage-fill helpers (`fill_with_garbage*`) and `count_nonzero_bytes()` drive the assertions; `do_alloc_pages_order`, `do_kmalloc_size`, `do_vmalloc_size`, `do_kmem_cache_size`, and `do_kmem_cache_rcu_persistent` each encode a specific allocator contract. `REPORT_FAILURES_IN_FN()` standardizes per-suite logging.

Dependencies/integration: uses MM/page APIs, slab cache APIs, RCU, and vmalloc; `test_meminit_init()` runs all subtests at module load and returns `-EINVAL` on any aggregate failure.

Risks: allocator semantics vary by config and hardening features; the test assumes reallocated memory is zeroed where required and preserved for RCU-typesafe caches where required, so failures may expose config mismatches or allocator regressions. `kmem_cache_create("test_cache", ...)` is reused repeatedly but destroyed each time.

Study notes: the most informative parts are `check_buf()` and the RCU persistence test, because they spell out intended post-allocation/post-free memory visibility rules more clearly than comments elsewhere.

## `sources/bpf-next/lib/test_module.c`
Purpose: minimal module-load sanity test for the module subsystem itself.

Important symbols/configuration: `test_module_init()` prints `"Hello, world"`, `test_module_exit()` prints `"Goodbye"`; no parameters, no internal state.

Dependencies/integration: only depends on basic module/init/printk infrastructure; intended for manual loading when validating module signing/verification or loader plumbing.

Risks: essentially none in logic; value is operational, not algorithmic.

Study notes: this is a fixture module, not a subsystem test harness. Its main relevance is as a dependency-free target for loader-path experiments.

## `sources/bpf-next/lib/test_objagg.c`
Purpose: comprehensive test module for `linux/objagg.h`, covering non-delta aggregation, delta-based aggregation, stats accounting, and hint generation/consumption.

Important symbols/configuration: `struct world` tracks live roots/deltas and object references; `root_create/destroy` and `delta_create/destroy` are callback implementations for `objagg_ops`; `nodelta_ops` and `delta_ops` define the two behavior modes. The large `action_items[]` table is an executable scenario for expected root/delta counts and stats after each get/put.

Dependencies/integration: depends on objagg core, random bytes for root payload uniqueness, slab allocation, and module init/exit. `objagg_stats_get()` / `objagg_hints_get()` are central to verification.

Risks: stats-order checking is subtle; `check_expect_stats_neigh()` exists because ordering may vary among equal-count entries. The test assumes callback lifecycles and refcount behavior precisely match the documented aggregation model.

Study notes: start with `test_nodelta()` for the basic object lifecycle, then `test_delta()` for aggregation behavior, and finally `test_hints()` to see how a previously observed distribution is re-encoded into reusable placement hints.

## `sources/bpf-next/lib/test_objpool.c`
Purpose: stress/performance and lifecycle test for the lockless object pool (`linux/objpool.h`) in both synchronous reuse mode and asynchronous refcount/RCU-driven teardown mode.

Important symbols/configuration: `struct ot_test` defines each scenario (sync/async, object size, duration, bulk counts, hrtimer cadence); `ot_bulk_sync()` and `ot_bulk_async()` are the hot paths; `g_testcases[]` enumerates normal, hrtimer, overrun, and async cases for compact and vmalloc-sized objects.

Dependencies/integration: uses objpool APIs, per-CPU state, kthreads, hrtimers, RCU, completions, and explicit memory-accounting wrappers (`ot_kzalloc` / `ot_kfree`) to report leaks by allocator type.

Risks: concurrency-heavy and timing-sensitive; async mode relies on `call_rcu()` plus worker-visible `stop` propagation before pool finalization. The module intentionally returns `-EAGAIN` from init so it unloads after running.

Study notes: this file is both a correctness and contention harness. Focus on `ot_start_sync()` vs `ot_start_async()` to understand the two lifecycle models, and on `ot_mem_report()` to see how it detects leaked control structures.

## `sources/bpf-next/lib/test_parman.c`
Purpose: randomized self-test for `parman` using the list-sort algorithm (`PARMAN_ALGO_TYPE_LSORT`), verifying resize/move callbacks and array ordering invariants under repeated add/remove operations.

Important symbols/configuration: `TEST_PARMAN_*` constants size the random workload; `test_parman_resize()` and `test_parman_move()` are the host callbacks given to `parman_create()`; `test_parman_run()` randomly toggles item presence, while `test_parman_check_array()` validates ordering, index consistency, and resize-step slack rules.

Dependencies/integration: uses `linux/parman.h`, pseudo-random state, heap allocation, and module init/exit; only the lsort backend is exercised here.

Risks: randomized priorities are unique but non-deterministic apart from the fixed seed; correctness depends on mirror-maintaining `prio_array` exactly following `parman_item.index`. This test checks structural invariants, not performance.

Study notes: the key design is that `parman` drives external storage via resize/move callbacks, and the test validates that external mirror rather than inspecting `parman` internals directly.

## `sources/bpf-next/lib/test_ref_tracker.c`
Purpose: small self-test for reference-tracker diagnostics, intentionally creating leaks and a double-free warning case.

Important symbols/configuration: the `TRT_ALLOC()` macro emits many distinct noinline allocation callsites so leak reports retain differentiated stack traces; `test_ref_tracker_timer_func()` allocates one tracker from timer context with `GFP_ATOMIC`; `test_ref_tracker_init()` frees trackers 2..19, frees tracker 2 again, and exits the directory with trackers 0 and 1 still live.

Dependencies/integration: uses `ref_tracker_dir_init/exit`, timers, atomics, and slab; module init performs all testing.

Risks: expected warnings are part of the test outcome. Consumers must interpret logs as success signals for diagnostics, not as ordinary failures.

Study notes: this file is best read as a trigger matrix for tracker reporting paths: normal alloc/free, timer-context alloc, double free, and leak-on-exit.

## `sources/bpf-next/lib/test_rhashtable.c`
Purpose: broad self-test and benchmark for `rhashtable` and `rhltable`, covering insertion/removal, max-size enforcement, duplicate-key rhlist behavior, traversal under resize, and concurrent multi-threaded access.

Important symbols/configuration: module params (`parm_entries`, `runs`, `max_size`, `shrinking`, `size`, `tcount`, `enomem_retry`) shape workload; `insert_retry()` normalizes `-EBUSY`/optional `-ENOMEM` retry behavior; `test_rhashtable()`, `test_rhltable()`, `test_insert_duplicates_run()`, and `threadfunc()` are the main suites. `test_rht_params` and `test_rht_params_dup` define normal vs duplicate-list table behavior.

Dependencies/integration: depends on rhashtable/rhltable core, RCU, kthreads, vmalloc, waitqueues, and random helpers; `test_rht_init()` runs both single-thread and optional multi-thread modes.

Risks: this mixes benchmarking with validation, so timings and occasional resize-related traversal events (`-EAGAIN`) are expected. Multi-thread tests rely on coordinated startup via `startup_count`; failures may expose concurrency bugs or resource exhaustion. Some workloads can be expensive (`rhltable_remove` comment notes long runtimes).

Study notes: use this file to understand API surfaces: `rhashtable_insert_fast/remove_fast/lookup_fast`, walker API, `rhltable_insert/remove/lookup`, and how duplicate entries are represented through `rhlist_head`.

## `sources/bpf-next/lib/test_static_key_base.c`
Purpose: support module exporting baseline static keys for cross-module static-key testing.

Important symbols/configuration: exports old-style `struct static_key` instances and new-style `DEFINE_STATIC_KEY_{TRUE,FALSE}` instances; `test_static_key_base_init()` inverts the “inv” variants so consumers can validate both default and toggled states.

Dependencies/integration: depends on jump-label/static-key infrastructure and symbol export; meant to be loaded alongside `test_static_keys.c`.

Risks: no self-verification here; correctness is observed indirectly by external consumers. It mutates key state at init, so load order matters for tests expecting inverted baselines.

Study notes: this is fixture/setup code, not a full test. The important distinction is old API vs new typed wrappers (`static_key_true/false`).

## `sources/bpf-next/lib/test_static_keys.c`
Purpose: validation module for static key semantics across old/new APIs and internal/external keys, including branch helpers and runtime inversion.

Important symbols/configuration: `test_key_func` generates wrappers for `static_key_true/false` and `static_branch_likely/unlikely`; `struct test_key` records expected initial state, the key pointer, and the probing function. `verify_keys()` checks both `static_key_enabled()` and branch helper behavior; `invert_keys()` toggles each unique key once per pass.

Dependencies/integration: depends on jump-label infrastructure and the exported symbols from `test_static_key_base.c`.

Risks: assumes external fixture module has already inverted the `base_inv_*` keys. Failures can arise from load-order/setup issues as well as static-key logic regressions.

Study notes: this is a compact compatibility matrix between legacy and modern static-key APIs. The paired likely/unlikely probes are the most useful part when studying branch macro correctness.

## `sources/bpf-next/lib/test_sysctl.c`
Purpose: proc-sysctl test driver that registers a synthetic `/proc/sys/debug/test_sysctl` tree to exercise table registration, mount points, empty directories, constant helper values, min/max handlers, and bitmap/string/int proc handlers.

Important symbols/configuration: `struct test_sysctl_data` holds backing storage; `test_table[]` defines the main sysctls; `ctl_headers[]` tracks registrations across subtests. `test_sysctl_calc_match_int_ok()` verifies predefined `SYSCTL_*` integer constants against expected literal values.

Dependencies/integration: uses sysctl registration APIs, proc handlers like `proc_dointvec_minmax`, `proc_douintvec`, `proc_dostring`, and `proc_do_large_bitmap`; cleanup unregisters any successfully registered headers.

Risks: some subtests intentionally expect registration failure (`table_u8_over`, `table_u8_under`, mount-point misuse). The module’s observable output is partly the proc tree it leaves behind for external scripts to inspect.

Study notes: useful as a catalog of sysctl registration edge cases. The most concrete implementation guidance is in how `extra1/extra2` are used for min/max validation, including the special constant pointers like `SYSCTL_ZERO`.

## `sources/bpf-next/lib/test_ubsan.c`
Purpose: trigger a curated set of UBSAN-detectable undefined behaviors so sanitizer instrumentation can be validated.

Important symbols/configuration: each `test_ubsan_*()` function performs one class of UB and logs which `CONFIG_UBSAN_*` knob is relevant via `UBSAN_TEST()`. `test_ubsan_array[]` lists cases run at init; `skip_ubsan_array[]` documents tests omitted because they Oops the module.

Dependencies/integration: depends on UBSAN-enabled builds to be meaningful; otherwise functions still execute but only the printk context remains.

Risks: intentionally performs UB, so behavior depends on sanitizer coverage and kernel config. Some cases are excluded specifically because they crash too hard for this module harness.

Study notes: this is essentially a trigger inventory: signed overflow, shift UB, bounds, invalid bool/enum loads, and misalignment are all covered in isolated helpers.

## `sources/bpf-next/lib/test_vmalloc.c`
Purpose: stress/performance test suite for vmalloc-family allocators and related APIs, runnable concurrently across worker threads with configurable masks, repeats, and loop counts.

Important symbols/configuration: many module params control workload (`nr_threads`, `test_repeat_count`, `test_loop_count`, `nr_pages`, `use_huge`, `run_test_mask`, etc.). `test_case_array[]` enumerates cases such as fixed/random vmalloc sizes, alignment tests, per-cpu allocation, `kvfree_rcu`, `vm_map_ram`, and non-blocking `__vmalloc`; `xfail` marks cases expected to fail. `do_concurrent_test()` coordinates kthread workers via SRCU and completions.

Dependencies/integration: uses vmalloc, per-cpu allocators, bulk page allocation, SRCU, kthreads, and random APIs. The module returns `-EAGAIN` when built as a module so it unloads after execution.

Risks: this is a heavy stress harness with many allocation loops and concurrency; runtime and memory pressure are intentionally high. Some cases are expected failures (`align_shift_alloc_test`, `no_block_alloc_test`) and are counted separately.

Study notes: the test-mask plus `test_case_array[]` is the roadmap. `test_func()` shows the reporting model: per-case pass/fail/xfail counts and average time per repeat.

## `sources/bpf-next/lib/test_workqueue.c`
Purpose: benchmark module for `queue_work()` throughput and enqueue latency on an unbound sysfs-visible workqueue while sweeping workqueue affinity scopes.

Important symbols/configuration: module params `nr_threads` and `wq_items` size the benchmark; `bench_scopes[]` lists scopes written to `/sys/bus/workqueue/devices/bench_wq/affinity_scope`; `run_bench()` creates one kthread per online CPU/thread, times `queue_work()` calls, waits for completion, aggregates latencies, and reports throughput plus p50/p90/p95 enqueue latency.

Dependencies/integration: depends on `WQ_UNBOUND | WQ_SYSFS`, kernel file I/O (`filp_open`, `kernel_write`) to mutate sysfs affinity, kthreads, completions, sorting, and workqueue flushing.

Risks: benchmark validity depends on sysfs affinity-scope availability and permissions at runtime; file-write failures abort a scope run. Measured latency is enqueue cost only, not work execution duration, because the work function just completes a per-thread completion.

Study notes: this is a subsystem microbenchmark, not a correctness test. The central experiment is how `affinity_scope` affects `pool->lock` contention and queueing cost under parallel enqueue load.
