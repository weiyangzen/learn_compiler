# Research: sources/bpf-next/tools/perf/builtin-record.c

Source group: `group-004443-0bc21cbc2051`
Grouped report: `Docs/researches/groups/group-004443-0bc21cbc2051_research.md`

## `sources/bpf-next/tools/perf/builtin-record.c`
Purpose: implements `perf record`, from CLI parsing through event setup, mmap/AUX streaming, optional workload launch, synthesis of metadata, and final `perf.data` emission. It is the orchestration layer around `evlist`, `perf_session`, `perf_data`, AUX tracing, build-id capture, and sideband/BPF integration.

Important symbols/configuration:
- Core state lives in `struct record`, `struct record_thread`, `struct thread_mask`, and `struct switch_output`.
- Main control path is `cmd_record()` -> `__cmd_record()` -> helpers such as `record__open()`, `record__mmap()`, `record__start_threads()`, `record__mmap_read_all()`, `record__finish_output()`.
- Recording output is centralized in `record__write()`, which updates byte counters, enforces `--max-size`, and triggers switch-output on size thresholds.
- Parallel streaming is implemented with per-thread `pollfd`/mmap subsets plus control pipes; thread partitioning is configured by `--threads` and built by `record__init_thread_masks*()`.
- Async I/O support is behind `HAVE_AIO_SUPPORT`; compression is behind `HAVE_ZSTD_SUPPORT`; AUX snapshotting and file rotation use trigger state machines (`auxtrace_snapshot_trigger`, `switch_output_trigger`).
- Large option surface is defined in `__record_options`; config keys handled in `perf_record_config()` include `record.build-id`, `record.call-graph`, `record.aio`, and `record.debuginfod`.

Dependencies:
- Heavy reliance on perf util subsystems: `evlist/evsel`, `session`, `header`, `mmap`, `auxtrace`, `off_cpu`, `bpf-filter`, `synthetic-events`, `clockid`, topology/NUMA helpers, and symbol/build-id machinery.
- Integrates with kernel-facing perf ring buffers, optional `eventfd` wakeups, POSIX threads/signals, `sched_setaffinity`, and optional zstd/AIO/libbpf facilities.

Integration role:
- This file is the top-level producer for `perf report` and other readers: it decides what metadata/features are present in the file header, how samples are flushed, whether DSO/build-id info is synthesized eagerly or postprocessed, and how special modes such as `--latency`, `--off-cpu`, AUX snapshot, switch-output, and directory/per-thread output are encoded.

Risks:
- Global/static process state is extensive (`record`, `done`, `signr`, trigger state, thread-local `thread`), so reentrancy is poor and signal/thread interactions are delicate.
- Cleanup/error paths are complex, especially around thread startup/termination, mmap ownership, AIO refcounting, and file switching; these are likely bug-prone.
- Many feature combinations are disallowed or implicitly altered at runtime (`--threads` vs pipe/AUX/AIO/affinity, compression disabling build-id postpass, switch-output forcing timestamp filenames), so behavioral surprises are possible.
- `record__update_evlist_pollfd_from_thread()` assumes stable fd/index correspondence; mismatches become fatal.
- Signal-driven control (`SIGUSR2`, `SIGALRM`, `SIGCHLD`) and `eventfd` wakeup logic are correctness-critical for shutdown and snapshot/file-rotation behavior.

Study notes:
- Read in this order: option parsing/config, `record__auxtrace_init()`, `record__open()`, thread-mask setup, `__cmd_record()` main loop, then output finalization/switching.
- The key design split is “setup/synthesize/open” vs “steady-state polling and mmap draining”.
- For feature work, watch header feature bits in `record__init_features()` and file-format effects in `record__synthesize()` / `record__finish_output()`.
