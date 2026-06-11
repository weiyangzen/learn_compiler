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

## `sources/bpf-next/tools/perf/builtin-report.c`
Purpose: implements `perf report`, turning `perf.data` into aggregated histograms, callchains, branch/memory/block reports, task/mmap listings, or stats-only output across stdio/TUI/GTK frontends.

Important symbols/configuration:
- Main state is `struct report`, holding UI mode, histogram thresholds, time/cpu filters, branch/memory/latency flags, totals, and block-report data.
- Main flow is `cmd_report()` -> session/tool setup -> `__cmd_report()` -> `perf_session__process_events()` -> histogram collapse/resort -> browser/output.
- Event handlers include `process_sample_event()`, `process_read_event()`, `process_feature_event()`, `count_sample_event()`, and `count_lost_samples_event()`.
- Histogram population is driven through `hist_entry_iter` callbacks: `hist_iter__report_callback()` and `hist_iter__branch_callback()`.
- Mode selection is dynamic: branch mode (`SORT_MODE__BRANCH`), memory mode (`SORT_MODE__MEMORY`), tasks/mmaps mode, stats mode, header-only mode, total-cycles block mode, and ordered vs unordered raw trace.
- Config keys in `report__config()` include `report.group`, `report.percent-limit`, `report.children`, `report.queue-size`, `report.sort_order`, and `report.skip-empty`.

Dependencies:
- Depends on the same perf core libraries as record, but especially histogram/sort/annotation subsystems: `hists`, `sort`, `annotate`, `srcline`, `branch`, `mem-events`, `block-info`, `evswitch`, and UI backends.
- Uses `perf_session` as the reader/decoder and leans on feature/header processing for sample-type reconstruction, AUX decode setup, and branch/callchain availability.
- Optional frontend/tooling dependencies: S-Lang/GTK, zstd decompression, libtraceevent, DWARF-backed data-type annotation.

Integration role:
- This is the primary consumer of the file format produced by `builtin-record.c`. It interprets header features, sample types, synthesized events, branch/AUX payloads, and lost-sample records, then projects them into user-visible reports and browsing interfaces.

Risks:
- Behavior is heavily conditional on recorded sample bits; `report__setup_sample_type()` contains many compatibility checks and silent fallbacks, so missing record-time options can radically change output.
- Multiple mutually interacting modes exist (`branch`, `branch-history`, `mem-mode`, hierarchy, latency, disable-order, total-cycles); invalid combinations are only partially enforced.
- The file mixes event decoding, aggregation, annotation enablement, and UI routing, so reasoning about side effects is nontrivial.
- Task tree ordering (`task_list_cmp`) repeatedly resolves parent threads and must handle missing ancestry; odd or incomplete thread metadata can degrade output quality.
- TUI reload / input switching path re-enters setup with partially preserved globals (`sort_order`, callchain config), which is subtle.

Study notes:
- Read `cmd_report()` first to understand option-to-mode mapping, then `report__setup_sample_type()`, `process_sample_event()`, `report__collapse_hists()`, and `report__browse_hists()`.
- A useful mental model is a 3-stage pipeline: decode events into `session` state, accumulate per-evsel `hists`, then collapse/resort/render.
- If investigating wrong output, first verify the record-time sample bits and header features, because most report limitations originate from missing data rather than report-side logic.
