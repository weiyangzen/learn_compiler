## `sources/bpf-next/tools/perf/arch/x86/util/intel-bts.c`
- Purpose: wires Intel BTS into perf’s `auxtrace_record` interface for recording, metadata emission, snapshot handling, and teardown.
- Important symbols/configuration: `intel_bts_recording`, `intel_bts_info_fill()`, `intel_bts_recording_options()`, snapshot helpers (`intel_bts_parse_snapshot_options()`, `intel_bts_find_snapshot()`), and `intel_bts_recording_init()` which installs callbacks and sets branch-packet alignment.
- Dependencies/integration/risks: depends on perf PMU discovery, `evlist`/`evsel` ordering, TSC conversion, and AUX mmap sizing rules; notable risk is snapshot wrap detection being heuristic (`intel_bts_first_wrap()` scans buffer tail for nonzero data), plus `intel_bts_alloc_snapshot_refs()` overwrites the old pointer after `calloc()+memcpy()` without freeing the prior array.

## `sources/bpf-next/tools/perf/arch/x86/util/intel-pt.c`
- Purpose: full Intel PT recorder backend for perf, covering default config synthesis, PMU config validation, AUX metadata packing, switch-event tracking, sample/snapshot/full-trace sizing, and snapshot wrap detection.
- Important symbols/configuration: `intel_pt_recording`, config parsers (`intel_pt_parse_terms*()`), `intel_pt_default_config()`, `intel_pt_info_fill()`, `intel_pt_recording_options()`, sched-switch helpers, snapshot reference-buffer machinery, and `intel_pt_recording_init()` with `default_aux_sample_size = 4096`.
- Dependencies/integration/risks: integrates with sysfs PMU caps/format files, CPUID leaf `0x15`, perf switch-event/text-poke capabilities, and perf config key `intel-pt.all-switch-events`; major study points are complex mode interactions (`snapshot`, `sample`, `full_auxtrace`) and the two snapshot wrap paths (reference-buffer compare vs. nonzero-tail heuristic). `intel_pt_alloc_snapshot_refs()` has the same apparent old-array leak pattern as BTS.

## `sources/bpf-next/tools/perf/arch/x86/util/iostat.c`
- Purpose: implements perf `iostat` support for Intel uncore IIO PMUs by discovering root ports, building event groups, printing labels/prefixes, and converting counts into MB metrics.
- Important symbols/configuration: `iostat_metrics[]`, `struct iio_root_port`, root-port scan/filter helpers, `iostat_event_group()`, `iostat_prepare()`, `iostat_parse()`, and formatting/printing helpers.
- Dependencies/integration/risks: depends on sysfs layout under `bus/event_source/devices/uncore_iio_*`, regex-based filter parsing, and perf stat `evlist`/`evsel` storage via `evsel->priv`; watch ownership carefully because root-port objects move from global list state into event-private pointers, and `iostat_prepare()` recreates the evlist when existing `-e`/`-M` options are present.

## `sources/bpf-next/tools/perf/arch/x86/util/machine.c`
- Purpose: x86_64-only helper that creates extra kernel maps for entry trampolines discovered from kallsyms.
- Important symbols/configuration: `extra_kernel_map_info`, `find_extra_kernel_maps()`, and `machine__create_extra_kernel_maps()`; it first finds `_entry_trampoline`, then remaps each `is_entry_trampoline(name)` page with `pgoff` set to that symbol.
- Dependencies/integration/risks: depends on kallsyms parsing, symbol helpers like `is_entry_trampoline()`, and `machine__create_extra_kernel_map()`; if `/proc/kallsyms` access is restricted it exits quietly, so missing maps may be environmental rather than logic bugs.

## `sources/bpf-next/tools/perf/arch/x86/util/mem-events.c`
- Purpose: supplies x86-specific `perf_mem_event` tables for Intel and AMD memory profiling event selection.
- Important symbols/configuration: `perf_mem_events_intel`, `perf_mem_events_intel_aux`, `perf_mem_events_amd`, `perf_mem_events_amd_ldlat`, and `MEM_LOADS_AUX`.
- Dependencies/integration/risks: consumed by PMU init code in `pmu.c`; the format strings encode event syntax directly, so changes in PMU event names/caps must stay aligned with these tables.

## `sources/bpf-next/tools/perf/arch/x86/util/mem-events.h`
- Purpose: declares the x86 memory-event tables exported by `mem-events.c`.
- Important symbols/configuration: extern declarations for Intel/AMD base and ldlat/aux variants.
- Dependencies/integration/risks: thin ABI surface for `pmu.c`; correctness depends entirely on `PERF_MEM_EVENTS__MAX` staying consistent with the array definitions.

## `sources/bpf-next/tools/perf/arch/x86/util/pmu.c`
- Purpose: x86 PMU arch hook that marks PT/BTS as auxtrace-capable, selects memory-event tables, and adjusts Granite Rapids uncore cpumasks for SNC topology.
- Important symbols/configuration: `perf_pmu__arch_init()`, Granite Rapids detection (`x86__is_intel_graniterapids()`), SNC helpers (`snc_nodes_per_l3_cache()`, `uncore_cha_snc()`, `uncore_imc_snc()`, `gnr_uncore_cha_imc_adjust_cpumask_for_snc()`), and AMD `ldlat` handling.
- Dependencies/integration/risks: heavily sysfs- and topology-dependent; cpumask adjustment caches derived maps globally and mutates `pmu->cpus`, so study the lifetime/reference-counting path and edge cases when topology files are missing or unexpected.

## `sources/bpf-next/tools/perf/arch/x86/util/topdown.c`
- Purpose: x86 helpers for topdown perf metrics detection and synthetic insertion of the `slots` leader event.
- Important symbols/configuration: `TOPDOWN_SLOTS`, `topdown_sys_has_perf_metrics()`, `arch_is_topdown_slots()`, `arch_is_topdown_metrics()`, `arch_topdown_sample_read()`, and `topdown_insert_slots_event()`.
- Dependencies/integration/risks: depends on raw PMU encoding (`PERF_TYPE_RAW`) and event grouping semantics; the inserted event copies many properties from the metric event, so future `evsel` fields must stay in sync if cloning semantics matter.

## `sources/bpf-next/tools/perf/arch/x86/util/topdown.h`
- Purpose: declares the x86 topdown helper API.
- Important symbols/configuration: feature probe, event classifiers, and `topdown_insert_slots_event()`.
- Dependencies/integration/risks: header is straightforward; mismatch risk is mainly prototype drift against `topdown.c`.

## `sources/bpf-next/tools/perf/arch/x86/util/tsc.c`
- Purpose: provides raw `rdtsc()` access and derives TSC frequency for Intel systems.
- Important symbols/configuration: `rdtsc()`, `cpuinfo_tsc_freq()`, and `arch_get_tsc_freq()` which prefers CPUID leaf `0x15` and falls back to parsing `/proc/cpuinfo`.
- Dependencies/integration/risks: depends on x86 CPUID helpers and Intel vendor detection; fallback parsing is fragile because it assumes a `model name ... @ X.XXGHz` format.

## `sources/bpf-next/tools/perf/arch/x86/util/unwind-libunwind.c`
- Purpose: maps libunwind register numbers to perf’s x86 register IDs for stack unwinding support.
- Important symbols/configuration: `LIBUNWIND__ARCH_REG_ID()` with separate x86_64 and x86-32 switch tables.
- Dependencies/integration/risks: compile-time gated by `HAVE_ARCH_X86_64_SUPPORT` and non-remote libunwind build path; invalid register IDs are hard errors and logged.

## `sources/bpf-next/tools/perf/arch/xtensa/entry/syscalls/syscall.tbl`
- Purpose: syscall-number table for Xtensa, mapping numbers to ABI/name/entrypoint.
- Important symbols/configuration: four-column format (`number abi name entry`), reserved/available holes, and explicit time32/time64 transitions in later syscall slots.
- Dependencies/integration/risks: table-driven ABI input for generated syscall support; renumbering or accidental hole reuse would be externally visible and high risk.

## `sources/bpf-next/tools/perf/arch/xtensa/include/dwarf-regs-table.h`
- Purpose: supplies Xtensa DWARF register name strings when included by the generic dwarf-reg handling code.
- Important symbols/configuration: `xtensa_regstr_tbl[]` for `a0` through `a15`, gated by `DEFINE_DWARF_REGSTR_TABLE`.
- Dependencies/integration/risks: header-only data injection pattern; ordering must match DWARF register numbering exactly.

## `sources/bpf-next/tools/perf/bench/bench.h`
- Purpose: common bench declarations, shared timing globals, format constants, benchmark entrypoints, and a compatibility shim for `pthread_attr_setaffinity_np`.
- Important symbols/configuration: `bench__start/end/runtime`, `bench_format`, `bench_repeat`, benchmark function prototypes, and fallback `MADV_*HUGEPAGE` definitions.
- Dependencies/integration/risks: central ABI for many bench sources; the affinity shim silently turns affinity-setting calls into no-ops on unsupported platforms.

## `sources/bpf-next/tools/perf/bench/breakpoint.c`
- Purpose: two perf bench workloads around inheritable hardware breakpoints: thread creation/join stress and repeated enable/disable stress.
- Important symbols/configuration: `breakpoint_setup()`, passive/active worker helpers, `bench_breakpoint_thread()`, and `bench_breakpoint_enable()` with parse-options-controlled thread/breakpoint counts.
- Dependencies/integration/risks: directly uses `SYS_perf_event_open` and `PERF_EVENT_IOC_*`; the thread benchmark shares a single `repeat` counter across parallel workers with relaxed atomics, which is intentional load sharing but easy to misread.

## `sources/bpf-next/tools/perf/bench/epoll-ctl.c`
- Purpose: benchmarks concurrent `epoll_ctl()` add/mod/del workloads on a shared epoll instance, optionally with nested epoll hierarchies and randomized operations.
- Important symbols/configuration: worker synchronization via `thread_lock`/conds, `nest_epollfd()`, `do_epoll_op()`, `do_random_epoll_op()`, and stats aggregation in `all_stats[]`.
- Dependencies/integration/risks: gated by `HAVE_EVENTFD_SUPPORT`; nesting logic uses one global `epollfdp` buffer, and RLIMIT_NOFILE is raised aggressively, so failures may be environment-driven rather than algorithmic.

## `sources/bpf-next/tools/perf/bench/epoll-wait.c`
- Purpose: benchmarks `epoll_wait()` throughput under single-queue or per-thread multi-queue models, with support for `EPOLLONESHOT`, edge-triggered mode, nesting, and randomized writer behavior.
- Important symbols/configuration: worker/writer thread split, `workerfn()`, `writerfn()`, `nest_epollfd()`, `multiq`, `oneshot`, `et`, `nonblocking`, and throughput stats.
- Dependencies/integration/risks: also gated by `HAVE_EVENTFD_SUPPORT`; correctness of the workload depends on writer pressure keeping fds ready, and the global `epollfdp` nesting storage is shared even in multi-queue mode.

## `sources/bpf-next/tools/perf/bench/evlist-open-close.c`
- Purpose: microbenchmark for perf event list construction, open, mmap, enable/disable, munmap, and close cycles.
- Important symbols/configuration: `bench__create_evlist()`, `bench__do_evlist_open_close()`, static `record_opts opts`, event-string replication via `bench__repeat_event_string()`, and per-iteration timing stats.
- Dependencies/integration/risks: depends on the full parse-events and evlist configuration path, including target validation and optional UID filtering; benchmark cost includes repeated map creation and parser work, not just kernel open/close.

## `sources/bpf-next/tools/perf/bench/find-bit-bench.c`
- Purpose: compares `for_each_set_bit` traversal against a plain bit-by-bit test loop across varying bitmap sizes and densities.
- Important symbols/configuration: `outer_iterations`, `inner_iterations`, `workload()`, x86 `asm_test_bit()` fallback, and `do_for_each_set_bit()`.
- Dependencies/integration/risks: uses bitmap helpers from kernel-style headers; stats objects are initialized once before the density loop, so timings accumulate across different `set_bits` cases rather than resetting per case.

## `sources/bpf-next/tools/perf/bench/futex-hash.c`
- Purpose: stresses kernel futex hash lookup by issuing failing `FUTEX_WAIT` calls over many futex addresses/threads.
- Important symbols/configuration: `bench_futex_parameters params`, `workerfn()`, `futex_wait()` with deliberately wrong expected value, optional `PR_FUTEX_HASH` tuning, and per-thread throughput stats.
- Dependencies/integration/risks: depends on bench-local futex wrappers and CPU affinity; end cleanup uses `free(cpu)` instead of `perf_cpu_map__put(cpu)`, which stands out against neighboring code.

## `sources/bpf-next/tools/perf/bench/futex-lock-pi.c`
- Purpose: benchmarks PI futex lock/unlock throughput with either one shared futex or per-thread futexes.
- Important symbols/configuration: `workerfn()` loop around `futex_lock_pi()`/`futex_unlock_pi()`, `create_threads()`, `params.multi`, and shared stats/synchronization.
- Dependencies/integration/risks: requires PI futex kernel support and uses CPU affinity per thread; the `goto again` retry path means transient lock-acquisition failures are absorbed into the measurement.

## `sources/bpf-next/tools/perf/bench/futex-requeue.c`
- Purpose: measures futex requeue latency by blocking threads on `futex1` and moving them to `futex2`, optionally via PI-aware operations.
- Important symbols/configuration: `workerfn()` (`futex_wait` vs `futex_wait_requeue_pi`), `params.nrequeue`, `params.broadcast`, `params.pi`, timing stats, and wake-after-requeue cleanup for the non-PI path.
- Dependencies/integration/risks: relies on repeated setup/teardown per `bench_repeat`; PI mode semantics differ because one waiter is always awoken, so reported counts are adjusted manually.

## `sources/bpf-next/tools/perf/bench/futex-wake-parallel.c`
- Purpose: benchmarks parallel futex wake latency by letting multiple waker threads wake disjoint shares of a common waiter pool.
- Important symbols/configuration: compile-time fallback when `pthread_barrier_t` is unavailable, `thread_data`, `waking_workerfn()`, barrier-synchronized wake start, and per-run/per-summary stats.
- Dependencies/integration/risks: all waiters share one futex to maximize hash-bucket contention; measurement is per-waker latency, not end-to-end waiter completion latency.

## `sources/bpf-next/tools/perf/bench/futex-wake.c`
- Purpose: simpler futex wake benchmark that wakes blocked threads in batches from one common futex.
- Important symbols/configuration: `params.nwakes`, `workerfn()`, `block_threads()`, and summary stats over repeated runs.
- Dependencies/integration/risks: behavior assumes all waiters are queued before waking starts (`usleep(100000)` staging); results are sensitive to scheduler timing and affinity layout.

## `sources/bpf-next/tools/perf/bench/futex.c`
- Purpose: helper implementation for futex hash-bucket bench controls via `prctl(PR_FUTEX_HASH, ...)`.
- Important symbols/configuration: `futex_set_nbuckets_param()` and `futex_print_nbuckets()`, plus local fallback definitions for `PR_FUTEX_HASH*`.
- Dependencies/integration/risks: kernel-interface dependent; if the prctl is unsupported or semantics differ, benchmarks fail hard rather than degrading gracefully.

## `sources/bpf-next/tools/perf/bench/futex.h`
- Purpose: small glibc-independent futex wrapper layer plus shared parameter struct for futex benchmarks.
- Important symbols/configuration: `struct bench_futex_parameters` and inline wrappers for wait, wake, PI lock/unlock, cmp-requeue, and requeue-PI operations.
- Dependencies/integration/risks: thin syscall wrappers expose kernel ABI directly; return-value/error conventions are Linux syscall conventions, so call sites must inspect both return and `errno` carefully.

## `sources/bpf-next/tools/perf/bench/inject-buildid.c`
- Purpose: benchmarks `perf inject -b` and `perf inject -b --buildid-all` by synthesizing perf stream records, feeding them through a child process, and measuring time/RSS.
- Important symbols/configuration: DSO collection via `nftw()`/`filename__read_build_id()`, synthetic event emitters (`synthesize_attr/fork/mmap/sample/flush`), child setup in `setup_injection()`, and loop driver `do_inject_loop()`.
- Dependencies/integration/risks: depends on `main()` being callable as perf inject, on `/usr/lib` DSO availability, and on exact perf record layouts/sample-id header math; `add_dso()` returning `1` to stop `nftw()` is intentional but easy to mistake for error flow.

## `sources/bpf-next/tools/perf/bench/kallsyms-parse.c`
- Purpose: microbenchmark for parsing `/proc/kallsyms`.
- Important symbols/configuration: `iterations`, dummy callback `bench_process_symbol()`, and `do_kallsyms_parse()` timing loop around `kallsyms__parse()`.
- Dependencies/integration/risks: almost entirely measures kallsyms parser/runtime environment; restricted `/proc/kallsyms` access will change behavior materially.

## `sources/bpf-next/tools/perf/bench/mem-functions.c`
- Purpose: shared benchmark engine for memcpy/memset/mmap workloads, with pluggable function tables, size/chunk/page/thread controls, and optional cycle-based timing.
- Important symbols/configuration: `bench_mem_common()`, `bench_params`, `bench_mem_info`, `function` table abstraction, `do_memcpy()`, `do_memset()`, `do_mmap()`, `bench_mmap()/bench_munmap()`, and x86 assembly-function registration via included defs.
- Dependencies/integration/risks: integrates parse-options, perf cycles event opening, hugepage mmap flags, and pthread-based mmap concurrency; notable study points are how throughput is normalized per thread and how mmap benchmarks treat populate vs demand faults.

## `sources/bpf-next/tools/perf/bench/mem-memcpy-arch.h`
- Purpose: declares architecture-specific memcpy benchmark entrypoints when x86_64 support is enabled.
- Important symbols/configuration: `MEMCPY_FN` macro expansion against `mem-memcpy-x86-64-asm-def.h`.
- Dependencies/integration/risks: purely a declaration bridge; correctness depends on the def file and assembly wrapper exporting matching symbol names/signatures.

## `sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm-def.h`
- Purpose: enumerates the x86_64 memcpy assembly variants exposed to the benchmark framework.
- Important symbols/configuration: `memcpy_orig` (`x86-64-unrolled`) and `__memcpy` (`x86-64-movsq`) entries.
- Dependencies/integration/risks: consumed by both declarations and function-table generation; names/descriptions must track the underlying kernel assembly implementations.

## `sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm.S`
- Purpose: user-space wrapper that repackages kernel `arch/x86/lib/memcpy_64.S` for the perf bench build.
- Important symbols/configuration: macro overrides for symbol visibility and exception-table helpers, `#define memcpy MEMCPY`, include of kernel assembly, and explicit `.note.GNU-stack`.
- Dependencies/integration/risks: binary-tooling relevant file; wrapper assumptions about kernel assembly macros are brittle, so upstream assembly changes can break user-space inclusion.

## `sources/bpf-next/tools/perf/bench/mem-memset-arch.h`
- Purpose: declares architecture-specific memset benchmark entrypoints when x86_64 is enabled.
- Important symbols/configuration: `MEMSET_FN` macro expansion via `mem-memset-x86-64-asm-def.h`.
- Dependencies/integration/risks: header-only bridge with the same signature/alignment risk pattern as the memcpy variant.

## `sources/bpf-next/tools/perf/bench/mem-memset-x86-64-asm-def.h`
- Purpose: enumerates x86_64 memset assembly variants used by the benchmark framework.
- Important symbols/configuration: `memset_orig` (`x86-64-unrolled`) and `__memset` (`x86-64-stosq`).
- Dependencies/integration/risks: table-driven metadata only; descriptions should stay aligned with the included kernel assembly source.

## `sources/bpf-next/tools/perf/bench/mem-memset-x86-64-asm.S`
- Purpose: user-space wrapper around kernel `memset_64.S` for benchmarking.
- Important symbols/configuration: symbol-visibility macro override, `#define memset MEMSET`, kernel assembly inclusion, and `.note.GNU-stack`.
- Dependencies/integration/risks: ABI/build sensitivity is the same as the memcpy wrapper; any kernel macro contract change can surface as assembly build failures here.

## `sources/bpf-next/tools/perf/bench/numa.c`
- Purpose: large NUMA benchmark harness that spawns processes/threads, allocates global/process/thread memory with configurable placement and access patterns, and reports bandwidth plus convergence behavior.
- Important symbols/configuration: `struct params`, shared `global_info`, CPU/node binding parsers (`parse_setup_cpu_list()`, `parse_setup_node_list()`), memory alloc/bind helpers, `do_work()`, `worker_thread()`, `worker_process()`, convergence analysis, and the built-in `tests[][]` suite behind `-a`.
- Dependencies/integration/risks: depends on libnuma, mempolicy syscalls, shared-memory synchronization primitives, THP/hugetlb behavior, CPU/node topology, and process forking; this file is dense and stateful, so the highest-value study path is option parsing -> init/binding -> worker memory access -> convergence reporting.
