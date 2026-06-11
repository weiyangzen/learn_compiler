# Research: sources/bpf-next/tools/perf/tests/shell/record_bpf_filter.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record_bpf_filter.sh`
Validates perf sample filtering through BPF expressions. It checks privilege/BPF support, basic IP filtering, mandatory sample-type enforcement (`cpu`, `code_pgsz`, `cgroup`), per-event multi-filtering, and cgroup-filter semantics. Dependencies are `perf record --filter`, `perf script/report`, and kernel/libbpf support; non-root can yield a “setup-filter pin” guidance path. Integration role is coverage of the filter parser, sample flag validation, and record-time filter execution. Risk: one kernel-version special case (`^6.2`) is hardcoded for unsupported behavior.
