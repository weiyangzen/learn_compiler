# Research: sources/bpf-next/tools/perf/util/header.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/header.c`
- Purpose: core `perf.data`/pipe header implementation. It serializes, deserializes, prints, and processes header feature sections, plus full file/pipe headers, attribute tables, build-id records, and feature records arriving in stream mode.
- Important symbols/config: `feat_ops[]` is the dispatch table tying each `HEADER_*` feature to `write_*`, `print_*`, and `process_*` handlers; `perf_file_header`, `perf_pipe_file_header`, `perf_file_section`, `feat_fd`, and helpers like `do_write`, `do_read_u32/u64`, `do_read_string`, `do_write_bitmap` define the wire format mechanics. Hard caps such as `MAX_BPF_DATA_LEN`, `MAX_GROUP_DESC`, `MAX_NUMA_NODES`, `MAX_PMU_CAPS`, and `MAX_SCHED_DOMAINS` are defensive parse limits.
- Dependencies/integration: heavily coupled to `perf_session`, `evlist`/`evsel`, `perf_env`, PMU scanning, build-id handling, auxtrace, traceevent/libbpf conditionals, sysfs/procfs topology readers, and arch hooks (`get_cpuid`, `get_cpuid_str`, `strcmp_cpuid_str`). This file is the bridge between on-disk/header ABI and runtime `perf_env`/session state.
- Risks: lots of ABI-compatibility and ownership complexity. Visible parse paths do bounds checks, endian swaps, and legacy quirks, but some error exits appear to leak partially built state (`process_numa_topology`, `process_mem_topology`, `process_cpu_domain_info`). `write_cache` uses a stack VLA sized by `cpu__max_cpu().cpu * MAX_CACHE_LVL`, so very large CPU counts increase stack pressure.
- Study notes: follow the lifecycle in this order: `perf_session__do_write_header` -> `perf_header__adds_write` -> `feat_ops[]` for writing, then `perf_file_header__read`/`perf_session__read_header`/`perf_header__process_sections` for file-mode reads, and `perf_event__process_feature` for pipe-mode feature records.
