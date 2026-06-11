# Research: sources/bpf-next/tools/perf/builtin-kvm.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-kvm.c`
- Purpose: implements `perf kvm` subcommands, especially `stat` workflows for KVM tracepoint recording, offline reporting, and optional live reporting.
- Important symbols:
  - `cmd_kvm()` dispatches `record`, `report`, `top`, `diff`, `buildid-list`, and `stat`.
  - `kvm_cmd_stat()` routes `perf kvm stat {record,report,live}` and falls back to `cmd_stat`.
  - `struct kvm_hists`, `struct kvm_dimension`, `struct kvm_fmt` build custom histogram columns/sort keys for KVM event stats.
  - `find_create_kvm_event()`, `handle_begin_event()`, `handle_end_event()`, `handle_kvm_event()` form the event pairing/stat accumulation path.
  - `read_events()` handles offline `perf.data` processing; `kvm_events_live()` and helpers build the live tracepoint session.
- Configuration/guards:
  - Large parts are compiled only with `HAVE_LIBTRACEEVENT`; live mode additionally needs `HAVE_TIMERFD_SUPPORT`.
  - Default KVM data file name is chosen by `get_filename_for_perf_kvm()` from `perf_host` / `perf_guest`.
  - Supported sort keys are hardcoded in `is_valid_key()`; output columns are rebuilt by `kvm_hists__reinit()`.
- Dependencies:
  - Heavy use of perf core session/evlist/evsel/hists APIs, browser UI, ordered events, tracepoint decoding, and `util/kvm-stat.h` ops tables.
  - ISA- and machine-specific behavior is delegated via `register_kvm_events_ops()`, `cpu_isa_init()`, `kvm_events_tp()`, `kvm_skip_events()`.
- Integration role:
  - Bridges raw KVM tracepoints into perf hist entries and user-facing tabular/browser output.
  - Reuses generic `cmd_record`, `cmd_report`, `cmd_top`, `cmd_stat`, but injects KVM-specific event selection and reporting logic.
- Risks:
  - Live mode is stateful and timing-sensitive: mismatched begin/end timestamps, partial mmap flushing, and dropped events are explicitly handled but still fragile.
  - Per-vCPU storage expands dynamically with `realloc`; failed expansion drops state.
  - Output/sort key handling is string-based and limited to predefined names.
- Study notes:
  - Read the flow in this order: `cmd_kvm` -> `kvm_cmd_stat` -> `kvm_events_report_vcpu`/`kvm_events_live` -> `process_sample_event` -> `handle_kvm_event`.
  - The histogram layer is custom but thin: dimensions only wrap `struct kvm_event` fields into perf HPP callbacks.
