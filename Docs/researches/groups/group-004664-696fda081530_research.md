## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-console.sh`
Purpose: post-processes an `rcutorture` console log, classifying hard failures, sequence anomalies, assertion-style badness, and optional extracted ftrace output. It is a report generator and gatekeeper for downstream result directories.

Important symbols/configuration: `TORTURE_SUITE` changes behavior by skipping “proper termination” checks for `rcuscale` and `refscale`; exit codes distinguish failure classes (`1` unreadable file, `2` warning with success, `3` hotplug failure case). It builds `$file.diags` and `$file.ftrace`, and uses temp files `$T.seq` and `$T.diags`.

Dependencies/integration: sources external `functions.sh` and invokes `console-badness.sh`; relies on helpers like `print_warning`, `print_bug`, and `extract_ftrace_from_console`. It is clearly intended as a leaf analysis step in the larger `kvm.sh`/`torture.sh` pipeline.

Risks: heavy text parsing assumes stable kernel log formats (`ver:`, `SUCCESS`, `FAILURE`, `!!!`, lockdep banners). There is a likely bug where `n_lockdep` is computed but `n_badness` is appended as the lockdep count.

Study notes: the most subtle logic is the `awk` block that detects non-monotonic torture version numbers and treats repeated terminal values as “GP HANG”. Also note that diagnostics from sibling `*.diags` files are concatenated, so this script aggregates rather than owns all findings.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/srcu_lockdep.sh`
Purpose: runs targeted SRCU lockdep scenarios and checks whether each run succeeds or fails according to expectation. It is an expectation-based regression harness, not a generic torture runner.

Important symbols/configuration: `--datestamp` redirects result placement; the main matrix uses `d`, `t`, `c` to build `rcutorture.test_srcu_lockdep` values, plus a second pass for mixed reader flavors (`0x1`, `0xf`). `nerrs` drives the final exit status.

Dependencies/integration: sources `functions.sh`, sets `RCUTORTURE`, prepends `bin` to `PATH`, and shells out to `tools/testing/selftests/rcutorture/bin/kvm.sh`. It moves `kvm.sh` output into `res/$ds/$val` and inspects `.config` plus `SRCU-P/console.log`.

Risks: it assumes `kvm.sh` produces `.config` in the current directory and a specific result tree layout. `mv "$T/kvm.sh.out" "$RCUTORTURE/res/$ds/$val"` relies on that destination already being a directory.

Study notes: the core contract is “some scenarios must fail”; this script encodes negative testing for lockdep detection, not just functional success. The error summarization deliberately scrapes `rcu_torture_init_srcu_lockdep` lines to preserve kernel-side reasoning.

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/torture.sh`
Purpose: top-level orchestration script for many RCU-related overnight/selftest workloads, including build-only checks, `kvm.sh` runs, result summarization, and result-directory post-processing. This is the central scheduler for the visible `rcutorture` shell subset.

Important symbols/configuration: numerous `do_*` toggles gate suites (`rcutorture`, `locktorture`, `scftorture`, `rcuscale`, `refscale`, `kvfree`, `rt`, `srcu_lockdep`, `rcu_rust`, `clocksourcewd`). CPU budgeting is derived from `identify_qemu_vcpus`, with separate build, scale, and compression concurrency knobs. `torture_one` and `torture_set` are the key execution abstractions.

Dependencies/integration: sources `functions.sh`; delegates to `kvm.sh`, `kvm-again.sh`, `srcu_lockdep.sh`, `mktestid.sh`, `kcsan-collapse.sh`, GNU `make`, and `kunit.py`. It also introspects kernel source files `kernel/rcu/refscale.c` and `kernel/rcu/rcuscale.c` to enumerate scale primitive names.

Risks: extensive reliance on shell globals makes control flow stateful and fragile. Result parsing depends on emitted `Results directory:` lines, and compression/linking logic for `vmlinux.xz` assumes specific directory shapes for KASAN/KCSAN reruns.

Study notes: two notable patterns are reuse of the first `refscale`/`rcuscale` build via `kvm-again.sh`, and the “normal/KASAN/KCSAN” fan-out inside `torture_set`. The script also treats “all bugs were KCSAN failures” as a softer outcome than other failures.

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/lock/ver_functions.sh`
Purpose: supplies locktorture-specific boot parameter composition for config fragments. It adapts generic config/bootarg input into the per-kernel locktorture module arguments.

Important symbols/configuration: `locktorture_param_onoff()` conditionally adds `locktorture.onoff_interval=3` and `locktorture.onoff_holdoff=30` when CPU hotplug is enabled in config but not already present in bootargs. `per_version_boot_params()` always adds `stat_interval=15`, `shutdown_secs`, and `verbose=1`.

Dependencies/integration: depends on external helpers `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`, which are referenced but not shown. Intended to be sourced by other rcutorture tooling when composing kernel command lines.

Risks: shell backtick substitution flattens whitespace and makes quoting brittle. The hotplug detection semantics fully depend on the unseen helper implementations.

Study notes: this file is tiny but important because it centralizes per-suite parameter policy instead of duplicating bootarg literals in runners.

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcu/ver_functions.sh`
Purpose: supplies rcutorture-specific boot parameter defaults, adding safety/verbosity parameters only when absent. It is the richest of the visible `ver_functions.sh` variants.

Important symbols/configuration: `rcutorture_param_n_barrier_cbs()` injects `rcutorture.n_barrier_cbs=4`; `rcutorture_param_onoff()` adds CPU hotplug timing knobs; `rcutorture_param_stat_interval()` defaults stats to 15 seconds. `per_version_boot_params()` also adds `shutdown_secs`, `test_no_idle_hz=1`, and `verbose=1`.

Dependencies/integration: like the lock variant, depends on `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`. It is likely consumed during scenario bootarg generation rather than at runtime.

Risks: presence checks are simple `grep` substring matches, so malformed or commented strings could still suppress defaults. The defaults encode behavioral policy, so changing them affects many scenarios indirectly.

Study notes: the design is “append missing defaults, preserve explicit user settings”, which is the right pattern for config fragments.

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/rcuscale/ver_functions.sh`
Purpose: minimal rcuscale bootarg builder. It only adds rcuscale shutdown and verbosity policy.

Important symbols/configuration: `per_version_boot_params()` emits `rcuscale.shutdown_secs=$3`, `rcuscale.verbose=0`, then appends caller-supplied bootargs. No conditional logic is present.

Dependencies/integration: intended to be sourced by higher-level rcutorture scripts that pass existing bootargs/config paths.

Risks: because it omits any validation or deduplication, caller-supplied parameters can override or duplicate emitted ones.

Study notes: compared with `rcu`/`lock`/`scf`, scale suites are treated as simpler load generators with quiet output.

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/refscale/ver_functions.sh`
Purpose: refscale-specific companion to rcuscale’s helper, adding only shutdown and verbosity arguments.

Important symbols/configuration: `per_version_boot_params()` emits `refscale.shutdown_secs=$3`, `refscale.verbose=0`, and caller bootargs.

Dependencies/integration: same sourcing/invocation pattern as the other `ver_functions.sh` files.

Risks: same duplicate/override caveat as `rcuscale/ver_functions.sh`.

Study notes: refscale and rcuscale visibly share the same policy shape, suggesting the distinction lives in kernel-side suite code rather than shell orchestration.

## `sources/bpf-next/tools/testing/selftests/rcutorture/configs/scf/ver_functions.sh`
Purpose: builds boot parameters for `scftorture`, including optional CPU-hotplug toggles and standard shutdown/stat settings.

Important symbols/configuration: `scftorture_param_onoff()` adds `scftorture.onoff_interval=1000` and `onoff_holdoff=30` when config implies hotplug. `per_version_boot_params()` adds `stat_interval=15`, `shutdown_secs`, and `verbose=1`.

Dependencies/integration: depends on unseen `bootparam_hotplug_cpu` and `configfrag_hotplug_cpu`, mirroring the `rcu` variant.

Risks: same shell quoting and helper-coupling issues as the other config helpers.

Study notes: `scftorture` uses much larger on/off interval than `locktorture`, which hints that its hotplug disturbance is intended to be less aggressive.

## `sources/bpf-next/tools/testing/selftests/rdma/Makefile`
Purpose: declares the RDMA shell tests to kselftest build/run infrastructure.

Important symbols/configuration: `TEST_PROGS` lists four RXE-focused shell scripts; `include ../lib.mk` delegates installation/run logic to the common kselftest framework.

Dependencies/integration: integrates these shell scripts into the standard selftests harness without compilation.

Risks: no capability checks here; each script must self-police root/module/network prerequisites.

Study notes: the whole visible RDMA subset is pure shell and targets RXE socket behavior around namespaces/devices.

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_ipv6.sh`
Purpose: validates that creating and deleting an RXE link inside a network namespace correctly opens and closes the IPv6 UDP listener on port 4791.

Important symbols/configuration: uses fixed namespace/device names (`net6`, `veth0`, `veth1`, `rxe6`) and `IP6_ADDR=2001:db8::1/64`. `cleanup()` removes the namespace and unloads `rdma_rxe`.

Dependencies/integration: relies on `ip`, `rdma`, `ss`, `modinfo`, and `modprobe`; intended to be invoked by kselftest as a standalone script.

Risks: `exec > /dev/null` discards almost all output, so diagnosing failures depends entirely on explicit `echo` before exit and may still be limited. It does not check root explicitly, so privilege failures will surface indirectly.

Study notes: this is a narrow lifecycle test: namespace setup, RXE attach, port presence check, RXE delete, port absence check.

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_rping_between_netns.sh`
Purpose: creates host/namespace RXE devices and verifies end-to-end RDMA traffic with `rping`. It tests both listener creation and actual data-path connectivity.

Important symbols/configuration: fixed namespace `test1`, veth pair names, IPv4 addresses `1.1.1.1/24` and `1.1.1.2/24`, and port `4791`. `check_port()` abstracts host-vs-namespace socket validation.

Dependencies/integration: requires root, `rdma_rxe`, `ip`, `rdma`, `ss`, `ping`, and `rping`. The cleanup path removes both RXE links, veth, namespace, and module.

Risks: background `rping -s` startup is synchronized only by `sleep 1`, which is timing-sensitive. Like the other RDMA scripts, it suppresses stdout globally and depends on explicit failure echos.

Study notes: this is the only visible RDMA test that exercises user-space RDMA traffic, not just kernel socket lifecycle.

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_socket_with_netns.sh`
Purpose: tests that multiple RXE instances layered over local TUN devices share port behavior correctly: deleting one instance should not drop the port while another is still active.

Important symbols/configuration: uses `tun0`, `tun1`, `rxe0`, `rxe1`, and the fixed UDP port `4791`. `MODS` lists `tun` and `rdma_rxe` for load/unload.

Dependencies/integration: requires root and tools `ip`, `rdma`, `ss`, `modprobe`. Standalone shell kselftest.

Risks: the script name mentions “with_netns” but the visible code never creates a network namespace; the scenario is local TUN-only. That mismatch may confuse maintainers or indicate renamed scope.

Study notes: the behavioral contract is reference counting around the shared RXE UDP listener.

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_test_NETDEV_UNREGISTER.sh`
Purpose: verifies kernel cleanup when the backing netdev disappears without explicitly deleting the RXE link first. It targets the NETDEV_UNREGISTER teardown path.

Important symbols/configuration: fixed names `tun0`, `rxe0`, and port `4791`. The final checks require both `rdma link show` failure and port disappearance.

Dependencies/integration: depends on `modprobe`, `ip`, `rdma`, and `ss`; can be run by the kselftest harness as a shell script.

Risks: no explicit root check. The cleanup function uses unquoted shell variables in `rdma link del $RXE_NAME` / `ip link del $DEV_NAME`, which is harmless with current constants but less robust stylistically.

Study notes: compared with the other RDMA scripts, this one explicitly validates automatic kernel-side RXE object destruction.

## `sources/bpf-next/tools/testing/selftests/resctrl/Makefile`
Purpose: builds the `resctrl_tests` executable and exposes local headers to kselftest infrastructure.

Important symbols/configuration: `CFLAGS` adds hardening-ish defaults (`-D_FORTIFY_SOURCE=2`) plus kernel headers and `tools/include`; `TEST_GEN_PROGS := resctrl_tests`; `LOCAL_HDRS += $(wildcard *.h)` ensures header staging.

Dependencies/integration: includes `../lib.mk`; the target is rebuilt when any local `.c` changes via `$(wildcard *.c)`.

Risks: no per-file dependency granularity beyond wildcard rebuild; acceptable for selftests but coarse.

Study notes: the visible resctrl suite is a single binary composed from many C files rather than many standalone tests.

## `sources/bpf-next/tools/testing/selftests/resctrl/cache.c`
Purpose: shared cache/perf helpers for CAT/CMT-style tests. It abstracts perf event setup, LLC occupancy reads, and result formatting.

Important symbols/configuration: global `llc_occup_path[1024]` is the current resctrl measurement file target. Key helpers are `perf_event_attr_initialize()`, `perf_open()`, `perf_event_measure()`, `measure_llc_resctrl()`, and `show_cache_info()`.

Dependencies/integration: depends on `resctrl.h` APIs including `perf_event_open`, `ksft_*` logging, and the shared `struct perf_event_read`. Used by cache tests rather than being a runnable test itself.

Risks: `perf_open()` ignores the return of `perf_event_reset_enable(pe_fd)`, so a failed reset/enable still returns a seemingly valid fd. Result file parsing/writing elsewhere assumes the exact `Pid: ... llc_value: ...` shape emitted here.

Study notes: this file bridges two measurement sources: hardware perf cache misses and resctrl filesystem occupancy.

## `sources/bpf-next/tools/testing/selftests/resctrl/cat_test.c`
Purpose: implements CAT validation by shrinking CBM masks, running a cache-touch workload, and checking that LLC misses rise as cache allocation shrinks. It also tests non-contiguous CBM support.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MIN_DIFF_PERCENT_PER_BIT=1`, result file `result_cat`. `cat_test()` performs repeated schemata rewrites and perf measurements; `check_results()` consumes the generated result file in groups of five runs per mask.

Dependencies/integration: uses many helpers from `resctrl.h`/`cache.c`/`resctrlfs.c`: affinity pinning, buffer allocation, schemata writes, CBM discovery, vendor detection, and perf measurement. Exposes three `struct resctrl_test` instances: `l3_cat_test`, `l3_noncont_cat_test`, `l2_noncont_cat_test`.

Risks: result parsing assumes token index 3 always holds the LLC value. `noncont_cat_run_test()` uses `return !ret == !sparse_masks;`, which is compact but opaque and easy to misread.

Study notes: the CAT test logic is half workload generation, half file-based post-analysis. The non-contiguous CBM checks compare kernel-advertised `sparse_masks` support against architectural capability from CPUID or vendor rules.

## `sources/bpf-next/tools/testing/selftests/resctrl/cmt_test.c`
Purpose: validates LLC occupancy reporting (CMT) by allocating a cache portion, running a fill-buffer workload, and comparing measured occupancy against expected cache span.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MAX_DIFF=2000000`, `MAX_DIFF_PERCENT=15`, and `CON_MON_LCC_OCCUP_PATH` format the monitored file path. `cmt_init()` sets `llc_occup_path`; `cmt_setup()` drives a fixed five-run lifecycle; `cmt_measure()` sleeps one second before reading occupancy.

Dependencies/integration: uses the generic `resctrl_val()` driver with callbacks filled into `struct resctrl_val_param`. Exposes `cmt_test` into the master test list.

Risks: occupancy validation is simple average-vs-span thresholding and may be noisy on systems with SNC or other cache topology effects; the file even emits a specific SNC support warning. Path construction hardcodes `mon_L3_%02d`, so this is L3-specific.

Study notes: unlike CAT, CMT is pure monitor-side validation; schemata mask is fixed and the benchmark loop is driven by callback hooks.

## `sources/bpf-next/tools/testing/selftests/resctrl/fill_buf.c`
Purpose: provides the default in-process memory benchmark used by several resctrl tests. It is tuned to generate cache and memory traffic while resisting prefetcher artifacts.

Important symbols/configuration: cacheline size constants (`CL_SIZE=64`, `PAGE_SIZE`, `MB`) and prime stride `FILL_IDX_MULT=23`. Key functions are `mem_flush()`, `fill_cache_read()`, `alloc_buffer()`, and `get_fill_buf_size()`.

Dependencies/integration: depends on global `value_sink` from `resctrl_tests.c` to prevent optimization, and on `get_cache_size()` from `resctrlfs.c`. It is reused by MBM/MBA/CMT and CAT when no external benchmark is supplied.

Risks: `posix_memalign()` error handling checks `ret < 0`, but POSIX returns positive error codes, so allocation failure can slip through incorrectly. The busy-loop mode in `fill_cache_read(..., false)` intentionally never returns until killed.

Study notes: the benchmark is deliberately read-heavy and uses irregular half-cacheline stepping to reduce hardware prefetch interference.

## `sources/bpf-next/tools/testing/selftests/resctrl/mba_test.c`
Purpose: validates Memory Bandwidth Allocation by stepping allocation percentages from 10% to 100% and comparing IMC-derived bandwidth against resctrl-reported bandwidth.

Important symbols/configuration: `ALLOCATION_MIN=10`, `ALLOCATION_MAX=100`, `ALLOCATION_STEP=10`, `NUM_OF_RUNS=5`, `MAX_DIFF_PERCENT=8`, result file `result_mba`. `mba_setup()` advances schemata every five runs; `show_mba_info()` averages per allocation bucket and skips low-bandwidth samples under `THROTTLE_THRESHOLD`.

Dependencies/integration: relies on `initialize_read_mem_bw_imc()`, `initialize_mem_bw_resctrl()`, `measure_read_mem_bw()`, and `resctrl_val()`. Exported as `mba_test`, vendor-limited to Intel.

Risks: static variables inside `mba_setup()` retain state across calls, so the callback is not reentrant and assumes one test instance per process lifetime. The comments say “100 to 10%”, but allocation starts at 10 and increments upward.

Study notes: the visible policy is tolerant of noisy low-bandwidth conditions by dropping them from pass/fail evaluation.

## `sources/bpf-next/tools/testing/selftests/resctrl/mbm_test.c`
Purpose: validates MBM by comparing resctrl-reported local memory bandwidth against IMC/perf-derived measurements over repeated one-second windows.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MAX_DIFF_PERCENT=8`, result file `result_mbm`. `mbm_setup()` optionally writes MB schemata `100` on the first run when the MB resource exists.

Dependencies/integration: uses the same callback-driven `resctrl_val()` infrastructure as MBA/CMT and the same IMC/resctrl measurement path from `resctrl_val.c`. Exported as `mbm_test`, also Intel-specific.

Risks: result parsing assumes exact field ordering in the output file (`token_array[5]` and `[3]`). There is no explicit guard against division by zero in `show_bw_info()` if `avg_bw_imc` unexpectedly becomes zero.

Study notes: MBM is simpler than MBA because there is no stepped policy sweep; it mostly checks agreement between two measurement planes.

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl.h`
Purpose: central ABI/header for the resctrl selftest binary. It defines shared constants, callback structs, measurement structs, and the public helper prototypes across the visible C files.

Important symbols/configuration: key structs are `user_params`, `resctrl_test`, `resctrl_val_param`, `fill_buf_param`, and `perf_event_read`. `ARCH_INTEL/AMD/HYGON` are bitmasks for test gating; `THROTTLE_THRESHOLD` and `MINIMUM_SPAN` encode benchmark policy.

Dependencies/integration: includes Linux perf, bits, compiler, and `kselftest.h`. All visible resctrl C files include this header.

Risks: `resctrl_val_param.filename` is fixed at 64 bytes, so callers writing longer names must be careful. The inline `cache_portion_size()` silently returns whole cache size when `full_cache_mask` has zero bits.

Study notes: this header expresses the suite’s architecture clearly: tests are callback objects run by a common harness.

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl_tests.c`
Purpose: main entrypoint and dispatcher for the resctrl test suite. It parses CLI options, checks environment, selects tests, and runs them under a uniform setup/cleanup model.

Important symbols/configuration: `resctrl_tests[]` registers MBM, MBA, CMT, and CAT variants. CLI flags are `-t` test/group list, `-n` cache bits, `-p` CPU, and `-b` benchmark command. `alloc_fill_buf_param()` interprets the special built-in `fill_buf` benchmark arguments.

Dependencies/integration: depends on nearly every helper layer: vendor detection via `/proc/cpuinfo`, resctrl mount/unmount, signal registration, feature checks, and individual `struct resctrl_test` objects. Emits kselftest plan/results.

Risks: `-b` handling intentionally grabs all remaining argv values and jumps out of option parsing, so ordering matters. The fill-buffer parser forcibly exits on malformed arguments rather than returning errors to caller.

Study notes: a subtle point is that `resctrl_tests[i]->disabled` is mutated globally when `-t` is used; the process assumes a single run configuration.

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl_val.c`
Purpose: shared measurement/execution engine for MBM/MBA/CMT-style tests, including IMC perf discovery, bandwidth collection, benchmark child management, and signal cleanup.

Important symbols/configuration: IMC discovery is based on `DYN_PMU_PATH`, `UNCORE_IMC`, and `events/cas_count_read`; `SCALE` converts raw counts. `resctrl_val()` is the main driver: pin parent, assign PID to resctrl, optionally prepare `fill_buf`, fork benchmark, loop `setup()`/`measure()`, then kill the child.

Dependencies/integration: consumed by MBM/MBA/CMT and linked with `resctrlfs.c` and `fill_buf.c`. Also owns global signal-path state `bm_pid` and `current_test`.

Risks: `ctrlc_handler()` exits `EXIT_SUCCESS` after cleanup even on interruption, which can hide failure context. The benchmark child is always killed with `SIGKILL`; there is no graceful shutdown or wait, so cleanup semantics rely on kernel process teardown.

Study notes: IMC enumeration parses sysfs dynamically rather than hardcoding PMU ids, which makes the code portable across IMC counts but tightly coupled to sysfs naming.

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrlfs.c`
Purpose: low-level resctrl filesystem and topology helper layer. It mounts/unmounts resctrl, discovers cache/domain properties, manages groups/tasks/schemata, exposes feature checks, and filters relevant dmesg output.

Important symbols/configuration: `RESCTRL_PATH`, `INFO_PATH`, `PHYS_ID_PATH`, plus helpers like `mount_resctrlfs()`, `get_domain_id()`, `get_cache_size()`, `write_bm_pid_to_resctrl()`, and `write_schemata()`. `snc_nodes_per_l3_cache()` and `snc_kernel_support()` encode SNC-specific topology handling.

Dependencies/integration: this is the core support library for all resctrl tests. It also exposes `perf_event_open()` syscall wrapping and generic `fgrep()`/`count_bits()` utilities.

Risks: some string handling uses fixed buffers and `sprintf`/`strncpy`, so paths are bounded but stylistically old. `cpus_offline_empty()` treats an empty read specially and otherwise returns false on parse errors, making SNC detection conservative.

Study notes: the file mixes filesystem operations with topology logic and signal-adjacent helpers, so it is the main “platform glue” unit of the suite.

## `sources/bpf-next/tools/testing/selftests/ring-buffer/Makefile`
Purpose: declares and builds the ring-buffer mmap selftest binary.

Important symbols/configuration: `TEST_GEN_PROGS = map_test`; `CFLAGS` adds linker `-no-as-needed`, warnings, and kernel headers. `include ../lib.mk` integrates with kselftest.

Dependencies/integration: builds a single C test harness executable.

Risks: none visible beyond standard harness assumptions.

Study notes: the corresponding test file targets tracefs ring-buffer mmap/snapshot behavior.

## `sources/bpf-next/tools/testing/selftests/ring-buffer/map_test.c`
Purpose: exercises tracefs raw ring-buffer mmap semantics and exclusion rules with snapshot mode. It validates meta-page fields, data mapping boundaries, and mutual exclusion between mmap readers and snapshots.

Important symbols/configuration: `TRACEFS_ROOT`, helper wrappers `__tracefs_write*`, `tracefs_reset()`, and `tracefs_cpu_map()`. Uses kselftest harness fixtures with subbuffer size variants (`4k`, `8k`) and a separate `snapshot` fixture.

Dependencies/integration: depends on `<linux/trace_mmap.h>`, the shared user-events tracefs setup helper header, and kselftest harness macros. It maps `trace_pipe_raw` per CPU and uses `TRACE_MMAP_IOCTL_GET_READER`.

Risks: `tracefs_cpu_map()` remaps based on `meta_struct_len` and `meta_page_size`; this assumes kernel metadata is self-consistent. Several checks require root and a mounted/configured tracefs environment.

Study notes: the most ABI-sensitive parts are the `struct trace_buffer_meta` interpretation and the mmap offset/length boundary tests.

## `sources/bpf-next/tools/testing/selftests/riscv/Makefile`
Purpose: top-level RISC-V selftests dispatcher that delegates build/install/run to architecture subdirectories only when building on RISC-V.

Important symbols/configuration: `RISCV_SUBTARGETS ?= abi hwprobe mm sigreturn vector cfi` when `ARCH` matches `riscv`; otherwise empty. Exports `CFLAGS` and `top_srcdir`, and loops through subdirs for `all`, `install`, `run_tests`, `emit_tests`, and `clean`.

Dependencies/integration: relies on each subdirectory having its own Makefile and on kselftest’s `lib.mk` conventions.

Risks: non-RISC-V hosts silently skip subtargets, which is intended but can mask misconfiguration if the caller expected cross-builds without setting `ARCH`/toolchain.

Study notes: this file is pure orchestration; architecture gating happens here, not in each child Makefile.

## `sources/bpf-next/tools/testing/selftests/riscv/abi/Makefile`
Purpose: builds the RISC-V ABI pointer masking test as a static binary.

Important symbols/configuration: `TEST_GEN_PROGS := pointer_masking`; explicit rule links `pointer_masking.c` with `-static`; includes `../../lib.mk`.

Dependencies/integration: uses `$(top_srcdir)/tools/include` and standard kselftest build flow.

Risks: static linking can fail on toolchains lacking static libc pieces, but that is a build-environment issue rather than code logic.

Study notes: the explicit link rule suggests the test wants minimal runtime/environment variation.

## `sources/bpf-next/tools/testing/selftests/riscv/abi/pointer_masking.c`
Purpose: validates RISC-V pointer masking (`PMLEN`) and tagged-address ABI behavior across prctl, dereference semantics, fork/exec inheritance, and sysctl enable/disable.

Important symbols/configuration: local fallbacks for `PR_PMLEN_SHIFT/MASK`; globals `min_pmlen` and `max_pmlen`; test groups in `tests[]` drive the plan count. Signal handling uses `sigsetjmp`/`siglongjmp` to classify SIGSEGV outcomes.

Dependencies/integration: depends on RISC-V tagged-address prctls, `/proc/sys/abi/tagged_addr_disabled`, `/dev/zero`, and a pipe for kernel pointer dereference tests. Emits all results through `kselftest.h`.

Risks: bit arithmetic like `1UL << (__riscv_xlen - pmlen - 1)` assumes valid shift ranges; the selected PMLEN values are constrained to avoid that. `execve("/proc/self/exe", ...)` relies on self-exec behavior and `argv[0][0]` sentinel logic.

Study notes: the distinction between “pointer can be dereferenced in userspace” and “kernel syscalls accept tagged user pointers” is central; the file tests both separately.

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/Makefile`
Purpose: conditionally builds the RISC-V CFI/shadow-stack selftest only when the toolchain supports the required ISA extensions and `-fcf-protection`.

Important symbols/configuration: `CFLAGS` adds `-march=rv64gc_zicfilp_zicfiss -fcf-protection=full`; the conditional shell compile probe decides whether to define `TEST_GEN_PROGS := cfitests`. Uses `gcc` explicitly in the default `cc` case to improve extension probing.

Dependencies/integration: includes `../../lib.mk`; if unsupported, prints a skip message during make evaluation.

Risks: build gating is toolchain-driven, not kernel-driven, so runtime support is still checked in code. The compile probe uses `/dev/null` and may behave differently across compilers.

Study notes: this Makefile is doing ABI/tooling qualification, not just compilation.

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/cfi_rv_test.h`
Purpose: shared low-level support for RISC-V CFI tests, especially raw syscalls and CSR access.

Important symbols/configuration: `my_syscall3`/`my_syscall5` inline asm wrappers, syscall numbers `__NR_prctl` and `__NR_map_shadow_stack`, CSR id `CSR_SSP`, and `csr_read`/`csr_write` helpers. Also defines child exit codes used by shadow-stack tests.

Dependencies/integration: included by `cfitests.c` and `shadowstack.c`; depends on `shadowstack.h` and RISC-V calling convention register names.

Risks: raw syscall wrappers bypass libc errno handling and require exact calling convention correctness. CSR helpers are architecture-specific and must only run on supporting hardware/kernel contexts.

Study notes: this header is the ABI-focused core of the CFI suite.

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/cfitests.c`
Purpose: entrypoint for CFI-related RISC-V tests, focusing on landing-pad/shadow-stack enablement and ptrace visibility of CFI state before delegating to shadow-stack subtests.

Important symbols/configuration: `sigsegv_handler()` distinguishes `SEGV_CPERR` from shadow-stack write faults. `cfi_ptrace_test()` uses `PTRACE_GETREGSET/SETREGSET` with `NT_RISCV_USER_CFI` to validate reported state bits and clear expected-landing-pad state.

Dependencies/integration: depends on `cfi_rv_test.h`, Linux `prctl`/`ptrace` constants, and `execute_shadow_stack_tests()` from `shadowstack.c`. Uses raw `prctl` syscalls rather than libc wrappers.

Risks: several failure paths call `ksft_exit_fail_msg()` and then `exit`, so the test is intentionally hard-fail. The code assumes glibc or loader has already enabled landing pads and shadow stack for the process.

Study notes: the visible test is more about kernel/user ABI reporting than triggering many direct CFI violations.

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.c`
Purpose: implements individual shadow-stack behavior tests: fork inheritance, `map_shadow_stack`, write protection, GUP via `/proc/self/mem`, and signal delivery.

Important symbols/configuration: `shstk_tests[]` is the test registry; `SHADOW_STACK_ALLOC_SIZE=4096`; helper call chains `foo/bar/zar` are used to exercise push/pop behavior and print `CSR_SSP`. `execute_shadow_stack_tests()` sets the plan and emits per-test results.

Dependencies/integration: depends on raw syscalls from `cfi_rv_test.h`, `shadowstack.h`, and `kselftest.h`. Called from `cfitests.c` after global setup.

Risks: some checks rely on child exit codes/signals instead of stronger state inspection. `gup_tests()` uses `lseek` on `/proc/self/mem` without checking return values carefully beyond read/write result.

Study notes: this file is the behavioral half of the CFI suite, complementing the ptrace/status checks in `cfitests.c`.

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.h`
Purpose: declares the shadow-stack test function type, registry struct, and exported entrypoints.

Important symbols/configuration: `shstk_test_func`, `struct shadow_stack_tests`, and prototypes for the five visible tests plus `execute_shadow_stack_tests()`.

Dependencies/integration: included by the CFI source files.

Risks: `char *name` is mutable though all visible names are string literals.

Study notes: this is a thin interface header; the interesting logic is all in `shadowstack.c`.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/Makefile`
Purpose: builds three static RISC-V hwprobe-related tests plus the shared syscall stub assembly.

Important symbols/configuration: `TEST_GEN_PROGS := hwprobe cbo which-cpus`; explicit static link rules combine each C file with `sys_hwprobe.S`.

Dependencies/integration: uses `../../lib.mk` and `tools/include`. The syscall shim is shared rather than relying on libc support.

Risks: like the ABI Makefile, static linking increases toolchain requirements.

Study notes: the visible hwprobe subset is tightly focused on syscall ABI and instruction/CPU capability discovery.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/cbo.c`
Purpose: validates hwprobe reporting and execution behavior for cache-block operations/extensions (`Zicbom`, `Zicboz`, `Zicbop`) and privileged `cbo.inval`.

Important symbols/configuration: instruction encoders `MK_CBO` and `MK_PREFETCH`, fault-skipping `fault_handler()`, and test registry `tests[]` with dynamic enablement. Command-line options `-m`/`-z` force SIGILL-based expectations for absent extensions.

Dependencies/integration: depends on `riscv_hwprobe()`, `sched_getaffinity()`, signal handlers, and RISC-V instruction encoding knowledge. Uses `cpu_set_t` to scope hwprobe queries and enforce consistent extension presence across selected harts.

Risks: inline instruction encodings are architecture- and endianness-sensitive. `fault_handler()` mutates PC by 4 bytes, assuming fixed-width faulting instructions.

Study notes: the file carefully distinguishes “extension absent everywhere in selected CPUs” from “mixed presence across CPUs”, treating the latter as a harness misconfiguration.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.c`
Purpose: basic syscall sanity test for `riscv_hwprobe`, including known/unknown keys and CPU set argument validation.

Important symbols/configuration: fixed plan of 5 tests; initializes eight probe pairs with keys `0..7` to inspect base behavior. Verifies unknown keys are rewritten to `-1` without blocking other elements.

Dependencies/integration: uses `riscv_hwprobe()` from the assembly shim and `kselftest.h`.

Risks: the fake CPU set trick (`cpus = -1`) assumes the kernel treats one-word all-ones as a valid set for size 1.

Study notes: this is the minimal ABI compliance test; more feature-rich behavior lives in `cbo.c` and `which-cpus.c`.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.h`
Purpose: declares the `riscv_hwprobe()` syscall wrapper and supplies an endian helper used by instruction-encoding tests.

Important symbols/configuration: `le32_bswap()` macro, plus the `riscv_hwprobe(...)` prototype. Includes `<asm/hwprobe.h>` for key/value definitions.

Dependencies/integration: shared across all visible hwprobe/vector helper sources.

Risks: none significant; it is a thin declaration layer.

Study notes: this header exists mainly to decouple tests from libc support level.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/sys_hwprobe.S`
Purpose: raw syscall shim for `riscv_hwprobe`.

Important symbols/configuration: hardcodes syscall number `258`, loads it into `a7`, performs `ecall`, and returns the kernel result unchanged.

Dependencies/integration: linked into multiple hwprobe and vector tests.

Risks: syscall number is ABI-sensitive; if it changes, all linked tests fail uniformly. No errno translation is performed, so callers must inspect raw negative returns.

Study notes: intentionally tiny to avoid libc dependency on new interfaces.

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/which-cpus.c`
Purpose: tests the `RISCV_HWPROBE_WHICH_CPUS` flag and also serves as a small CLI to print CPUs matching arbitrary probe pairs.

Important symbols/configuration: `help()`, `print_cpulist()`, and `do_which_cpus()` implement the utility mode; the default test mode uses a 7-test kselftest plan. It compares full-system vs current-affinity behavior and validates error cases.

Dependencies/integration: depends on `riscv_hwprobe()`, `cpu_set_t`, `sysconf(_SC_NPROCESSORS_ONLN)`, and probe key constants.

Risks: CLI mode uses `assert()` heavily, so malformed user input aborts instead of reporting friendly errors. `print_cpulist()` manually compresses ranges and is sensitive to CPU set iteration correctness.

Study notes: this file is both a selftest and a debugging tool for hwprobe selectors.

## `sources/bpf-next/tools/testing/selftests/riscv/mm/Makefile`
Purpose: builds two small mmap layout tests and a wrapper script that runs them under different stack limits.

Important symbols/configuration: `TEST_GEN_FILES := mmap_default mmap_bottomup`, `TEST_PROGS := run_mmap.sh`, and a combined `$(OUTPUT)/mm` target that links both source files with the shared header.

Dependencies/integration: includes `../../lib.mk`; `CFLAGS` adds local include path and GNU99.

Risks: the `$(OUTPUT)/mm` binary target is unusual because the actual visible runnable tests are `mmap_default` and `mmap_bottomup`; the combined target may just be a build artifact.

Study notes: the real behavior split is enforced by the shell wrapper and `ulimit`, not by one parameterized binary.

## `sources/bpf-next/tools/testing/selftests/riscv/mm/mmap_bottomup.c`
Purpose: asserts that the process uses bottom-up mmap layout under the relevant environment.

Important symbols/configuration: single harness test `infinite_rlimit` expects `memory_layout() == BOTTOM_UP`.

Dependencies/integration: depends on shared `mmap_test.h` and `run_mmap.sh` to establish unlimited stack before execution.

Risks: without the wrapper’s stack-limit change, the expectation may not hold.

Study notes: this is intentionally minimal; the environment setup is the interesting part.

## `sources/bpf-next/tools/testing/selftests/riscv/mm/mmap_default.c`
Purpose: asserts the default top-down mmap layout.

Important symbols/configuration: single harness test `default_rlimit` expects `memory_layout() == TOP_DOWN`.

Dependencies/integration: uses the same `mmap_test.h` helper and is intended to run before the wrapper modifies stack limits.

Risks: layout policy is kernel/arch specific; the test is meaningful only in the RISC-V selftests context established by the directory.

Study notes: paired with `mmap_bottomup.c`, this verifies the stack-limit-dependent layout switch.

## `sources/bpf-next/tools/testing/selftests/riscv/mm/mmap_test.h`
Purpose: shared helper/header for the mmap layout tests.

Important symbols/configuration: `TOP_DOWN`, `BOTTOM_UP`, `PROT`, `FLAGS`, and inline `memory_layout()` which mmaps two pages and compares returned addresses.

Dependencies/integration: included by both mmap tests and kselftest harness.

Risks: the helper never unmaps its allocations, though each test is tiny and process-lifetime-scoped. It infers layout from only two mappings.

Study notes: simple address comparison is enough here because only relative direction matters.

## `sources/bpf-next/tools/testing/selftests/riscv/mm/run_mmap.sh`
Purpose: wrapper that runs the two mmap layout tests under different stack limits to force different kernel mmap policies.

Important symbols/configuration: saves `original_stack_limit`, runs `./mmap_default`, sets `ulimit -s unlimited`, runs `./mmap_bottomup`, and restores the previous limit.

Dependencies/integration: standalone shell test invoked by kselftest.

Risks: assumes the shell supports `ulimit -s` and that restoring the exact original value is valid in the current environment.

Study notes: the script is the actual test orchestrator; the C programs only assert outcomes.

## `sources/bpf-next/tools/testing/selftests/riscv/sigreturn/Makefile`
Purpose: builds the static `sigreturn` test.

Important symbols/configuration: `TEST_GEN_PROGS := sigreturn`; explicit static link rule from `sigreturn.c`.

Dependencies/integration: standard `../../lib.mk` selftest pattern.

Risks: static linking caveat as above.

Study notes: the associated test targets vector-state preservation across signal return.

## `sources/bpf-next/tools/testing/selftests/riscv/sigreturn/sigreturn.c`
Purpose: validates that RISC-V vector state is restored across signal delivery, including modifications made by the signal handler itself.

Important symbols/configuration: `RISCV_V_MAGIC`, `DEFAULT_VALUE`, `SIGNAL_HANDLER_OVERRIDE`. `vector_sigreturn()` loads a vector register, intentionally faults, lets the handler advance PC, and then reads the vector register back.

Dependencies/integration: depends on `ucontext_t` layout with vector extension state, `<linux/ptrace.h>` definitions, and kselftest harness macros.

Risks: the handler walks extra extension state by assuming `__fpregs` is followed by a `__riscv_extra_ext_header` and then vector state. This is ABI-sensitive and kernel/libc-structure sensitive.

Study notes: the second test is the key one: it proves handler-written vector data survives `sigreturn`.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/Makefile`
Purpose: builds the RISC-V vector selftest suite, including normal binaries, nolibc exec tests, and shared helper objects.

Important symbols/configuration: `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_GEN_LIBS`, and `TEST_GEN_OBJ`; explicit rules build `sys_hwprobe.o` and `v_helpers.o` once and link several binaries statically. Nolibc binaries are compiled with `-nostdlib` and explicit `nolibc.h`.

Dependencies/integration: includes `../../lib.mk`; reuses the hwprobe syscall assembly from the sibling directory.

Risks: many binaries rely on static/nolibc builds and exact local relative paths like `./vstate_exec_nolibc`. Build and runtime environments must preserve that structure.

Study notes: this directory tests vector state across exec, prctl, ptrace, and initialization.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/v_exec_initval_nolibc.c`
Purpose: nolibc helper binary that inspects vector register contents immediately at process start to ensure exec clears inherited vector state.

Important symbols/configuration: it optionally uses either standard vector `vsetvli` or raw XTheadVector encoding to determine `vl`, then macro-expands `CHECK_VECTOR_REGISTER(v0..v31)` to verify every byte is zero.

Dependencies/integration: launched by `v_initval.c` via `launch_test()`. Built without libc and intended to avoid incidental function calls before register inspection.

Risks: the argv checks are inverted-looking (`strcmp(argv[2], "x")`) and rely on the exact calling convention from `launch_test()`. The repeated inline asm mutates the vector register while shifting out bytes, so correctness depends on reading and shifting in lockstep.

Study notes: this is a strict exec-sanitization test, not a general vector functional test.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/v_helpers.c`
Purpose: shared helper library for vector selftests: capability detection, vector register length probing, and exec-based child launching.

Important symbols/configuration: `is_vector_supported()`, `is_xtheadvector_supported()`, `get_vr_len()`, and `launch_test()`. It uses hwprobe keys for standard vector and vendor T-Head extension detection.

Dependencies/integration: linked into multiple vector test binaries; depends on `riscv_hwprobe()` and vendor header `<asm/vendor/thead.h>`.

Risks: `launch_test()` encodes boolean flags as presence/absence of `"x"` argv values, which callers and callees must match exactly. `get_vr_len()` falls back to inline instruction probing for XTheadVector.

Study notes: this file abstracts away standard-vs-vendor vector differences so the tests can focus on state semantics.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/v_helpers.h`
Purpose: declares the shared vector helper functions.

Important symbols/configuration: prototypes for capability checks, vector length query, and `launch_test()`.

Dependencies/integration: included by the vector C tests.

Risks: none visible.

Study notes: thin utility header only.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/v_initval.c`
Purpose: high-level harness test that verifies vector registers are zeroed across exec by launching the nolibc helper.

Important symbols/configuration: `NEXT_PROGRAM "./v_exec_initval_nolibc"` and a single harness test `v_initval`. It chooses XTheadVector mode if standard vector is absent but the vendor extension exists.

Dependencies/integration: depends on `v_helpers.h` and the exec helper binary.

Risks: relies on relative executable path and on the helper’s exit code semantics.

Study notes: this is the user-facing wrapper around the more delicate raw register inspection in `v_exec_initval_nolibc.c`.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/validate_v_ptrace.c`
Purpose: extensive ptrace validation for RISC-V vector state: absence before enablement, early debug visibility, syscall clobbering rules, and `SETREGSET` acceptance/rejection for valid/invalid CSR combinations.

Important symbols/configuration: global `chld_lock` coordinates parent/child; tests use `NT_RISCV_VECTOR` and `NT_PRSTATUS`. Two fixture families enumerate invalid and valid CSR variants with parameters for `vstart`, `vl`, `vtype`, `vcsr`, and `vlenb` constraints.

Dependencies/integration: depends on `v_helpers.h`, ptrace regset ABI structs, and kselftest harness fixtures. It exercises both standard vector and XTheadVector-specific encodings.

Risks: highly ABI-sensitive and architecture-specific; many checks assume exact kernel validation rules for vector CSR legality. Several child code paths use inline `ebreak` sequences and busy-wait globals, so ptrace timing must be stable.

Study notes: this is the most detailed ABI-conformance test in the visible vector subset. The fixture tables themselves are important study material because they encode what kernel accepts or rejects.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_exec_nolibc.c`
Purpose: nolibc helper that checks `PR_RISCV_V_*_CONTROL` inheritance and current/next-state behavior across fork/exec, including illegal instruction behavior when vector is off.

Important symbols/configuration: `THIS_PROGRAM "./vstate_exec_nolibc"`; `test_inherit` and `xtheadvector` are derived from argv markers. It compares parent `PR_RISCV_V_GET_CONTROL` values with child outcomes and uses child exit codes or `SIGILL` to infer kernel behavior.

Dependencies/integration: launched by `vstate_prctl.c` and uses `prctl`, `fork`, and `execve` directly under nolibc.

Risks: argument parsing again uses the `"x"` sentinel convention and non-obvious `strcmp` tests. The logic mixes current-state and next-state fields and is sensitive to exact bit layout constants from the kernel ABI.

Study notes: this helper is where the actual inheritance semantics are observed; `vstate_prctl.c` mainly drives it.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_prctl.c`
Purpose: validates `PR_RISCV_V_SET_CONTROL` / `GET_CONTROL` semantics, including unsupported-hardware behavior, on/off states, inheritance, and invalid argument rejection.

Important symbols/configuration: helper `test_and_compare_child()` sets control bits then launches `vstate_exec_nolibc`; local definitions for `PR_RISCV_V_VSTATE_CTRL_CUR_SHIFT/NEXT_SHIFT` clarify field layout. Tests cover current state, next state, inherit flag, and several `EINVAL` cases.

Dependencies/integration: depends on `v_helpers.h` and the nolibc exec helper binary. Uses kselftest harness macros.

Risks: assumes vector or XTheadVector support gates both prctl interface and child execution expectations. Some tests compare exact `errno` after failed `prctl`, so stale errno would matter if a call unexpectedly succeeded.

Study notes: this is the control-plane test; execution/data-plane checks live in the exec and ptrace helpers.

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_ptrace.c`
Purpose: focused ptrace smoke test for reading and modifying vector register state in a tracee.

Important symbols/configuration: `do_ptrace()` wraps `PTRACE_{GET,SET}REGSET` with `struct iovec`; child loads `v31` with `child_set_val`, traps, then verifies parent rewrote it to `parent_set_val`. The test plan is fixed at 2 (`GETREGSET` and `SETREGSET`).

Dependencies/integration: depends on `v_helpers.h`, vector support detection, and `NT_RISCV_VECTOR`/`NT_PRSTATUS` regsets.

Risks: the child uses standard vector inline asm only; unlike other vector files, there is no XTheadVector-specific instruction sequence in the child body. That could limit coverage on vendor-only implementations even though the initial support gate allows them.

Study notes: compared with `validate_v_ptrace.c`, this is a simpler end-to-end “can ptrace see and change vector state?” test.

## `sources/bpf-next/tools/testing/selftests/rlimits/Makefile`
Purpose: builds the `rlimits-per-userns` selftest.

Important symbols/configuration: `TEST_GEN_PROGS := rlimits-per-userns`; standard warning/debug `CFLAGS`.

Dependencies/integration: `include ../lib.mk` hooks it into kselftest.

Risks: none visible.

Study notes: the paired C file tests RLIMIT_NPROC interactions with user namespaces.

## `sources/bpf-next/tools/testing/selftests/rlimits/rlimits-per-userns.c`
Purpose: tests that `RLIMIT_NPROC` accounting is scoped per user namespace rather than globally blocking same-uid services after unsharing `CLONE_NEWUSER`.

Important symbols/configuration: `NR_CHILDS=2`, synthetic uid/gid `60000`, `setrlimit_nproc(1)`, and `I_AM_SERVICE` environment variable split parent and execed service roles. `fork_child()` drops uid/gid, unshares a user namespace, and execs the same binary in “service” mode.

Dependencies/integration: uses `setrlimit`, `setuid/setgid`, `unshare(CLONE_NEWUSER)`, `prctl(PR_SET_PDEATHSIG)`, signals, and `waitpid`. It is a standalone behavioral selftest, not using kselftest macros.

Risks: the parent polls and repeatedly sends `SIGUSR1`; the pass condition specifically expects children to be killed by `SIGUSR1`, so changes in child lifecycle could flip the interpretation. It assumes uid/gid `60000` are settable and meaningful in the environment.

Study notes: the test structure is clever: with `RLIMIT_NPROC=1`, two children only survive if each can create an isolated user namespace service without tripping the parent namespace’s per-user process limit.

## `sources/bpf-next/tools/testing/selftests/rseq/Makefile`
Purpose: builds the `rseq` selftest shared library and a family of executable tests/benchmarks with different compile-time feature flags.

Important symbols/configuration: generates `librseq.so` plus normal and extended programs; special rules add `BUILDOPT_RSEQ_PERCPU_MM_CID`, `BENCHMARK`, and `RSEQ_COMPARE_TWICE` variants. `CLANG_FLAGS += -no-integrated-as` is enabled for clang.

Dependencies/integration: includes `../lib.mk`, links with `-lpthread -ldl`, and sets `-Wl,-rpath=./` so binaries can find the just-built `librseq.so`.

Risks: relative rpath assumes execution from the build/output directory. The library/executable split means runtime linkage is part of test correctness.

Study notes: this Makefile is heavily parameterized because many rseq behaviors are compile-time specialization cases.

## `sources/bpf-next/tools/testing/selftests/rseq/basic_percpu_ops_test.c`
Purpose: exercises rseq-assisted per-CPU primitives through two data structures: a per-CPU spinlock-sharded counter and a per-CPU linked list.

Important symbols/configuration: `BUILDOPT_RSEQ_PERCPU_MM_CID` switches between CPU ID and mm_cid based helpers and validation. Key primitives are `rseq_this_cpu_lock()`, `rseq_percpu_unlock()`, `this_cpu_list_push()`, and `this_cpu_list_pop()`.

Dependencies/integration: depends on `rseq.h`, thread registration/unregistration, rseq compare/store helpers, pthreads, and scheduler affinity APIs. It is a direct consumer of the `librseq.so` ABI.

Risks: `CPU_SETSIZE`-sized arrays are large but fixed; correctness assumes allowed CPUs remain stable during the test. The comment explicitly notes external affinity interference could break the final sum invariant.

Study notes: this file is valuable for understanding how rseq primitives are intended to be composed into lock-like and lockless per-CPU algorithms.

## `sources/bpf-next/tools/testing/selftests/rseq/basic_test.c`
Purpose: basic smoke test for current CPU/node accessors provided by rseq.

Important symbols/configuration: `test_cpu_pointer()` iterates through allowed affinity CPUs, pins the process to each one, and checks `sched_getcpu()`, `rseq_current_cpu()`, `rseq_current_cpu_raw()`, `rseq_cpu_start()`, and node helpers.

Dependencies/integration: depends on `rseq.h`, scheduler affinity, and successful rseq registration.

Risks: it mutates process affinity repeatedly and assumes those syscalls succeed for every allowed CPU. There is no kselftest wrapper; failure is via `assert()` or `-1` exit.

Study notes: this is the simplest visible consumer of the rseq library and a good starting point for studying its basic thread registration contract.

## `sources/bpf-next/tools/testing/selftests/rseq/check_optimized.c`
Purpose: tiny probe that directly calls `__rseq_register_current_thread(true, false)` to check an optimized registration path.

Important symbols/configuration: no output, just returns `-1` on failure.

Dependencies/integration: depends on internal-ish `rseq.h` API rather than the higher-level wrapper functions.

Risks: because it emits no diagnostics, failures are low-context unless wrapped by the harness.

Study notes: this file is minimal by design; it likely exists to ensure a specific compiled path links and executes.

## `sources/bpf-next/tools/testing/selftests/rseq/compiler.h`
Purpose: internal helper header for rseq code generation and compiler workarounds, especially around `asm goto`.

Important symbols/configuration: `rseq_after_asm_goto()` emits a volatile asm memory clobber to work around known GCC/Clang miscompilations. It also defines token concatenation helpers and `rseq_unqual_scalar_typeof()` using C11 `_Generic` or C++ type traits.

Dependencies/integration: intended for inclusion by the rseq implementation headers/source, not as a standalone test asset.

Risks: compiler-version workarounds are intentionally broad and conservative; performance-sensitive code pays a small cost to avoid historic miscompilers.

Study notes: this header is part of the “binary-tooling-relevant” layer because it shapes how critical inline asm is compiled.

## `sources/bpf-next/tools/testing/selftests/rseq/legacy_check.c`
Purpose: validates legacy rseq ABI behavior where signal delivery updates `cpu_id_start` in the registered ABI area.

Important symbols/configuration: fixture `legacy`; `cpu_id_in_sigfn` captures the signal-observed value. `FIXTURE_SETUP` uses `__rseq_register_current_thread(true, true)` and skips if the kernel lacks rseq or glibc already owns registration.

Dependencies/integration: depends on `rseq.h`, direct access to `struct rseq_abi`, signals, and kselftest harness.

Risks: this test mutates `rs->cpu_id_start` directly, so it depends on the ABI area being writable and maintained by the kernel as expected for legacy mode. It can be skipped in glibc-managed environments.

Study notes: the interesting invariant is that both normal execution and signal context repopulate `cpu_id_start` after the test overwrites it with `-1`.
