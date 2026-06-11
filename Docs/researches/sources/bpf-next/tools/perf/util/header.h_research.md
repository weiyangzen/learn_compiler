# Research: sources/bpf-next/tools/perf/util/header.h

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/header.h`
- Purpose: public header for perf header/file-header handling. It defines feature IDs, on-disk structs, in-memory `perf_header`, and the feature operation interface used by `header.c`.
- Important symbols/config: `HEADER_*` enum is the stable feature namespace; `perf_file_header` and `perf_pipe_file_header` describe file/pipe prologs; `perf_header_feature_ops` defines the per-feature ABI hooks; `NAME_ALIGN`, `MAX_CACHE_LVL`, and `DEFAULT_CACHELINE_SIZE` expose small format/constants used elsewhere.
- Dependencies/integration: exports read/write/inject/process APIs for sessions and streamed events, plus arch/topology helpers (`get_cpuid*`, `build_caches_for_cpu`, `build_cpu_domain_map`). `perf_env` is embedded directly in `struct perf_header`, so header parsing populates global session environment state.
- Risks/study notes: `HEADER_FEAT_BITS` is fixed at 256, so feature growth must stay within that bitmap contract. This header is the map for understanding `feat_ops[]` in `header.c`.
