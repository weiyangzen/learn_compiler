# Research: sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/Context.c

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/Context.c`
- Purpose: Python C extension exposing perf scripting context helpers, sample decoding helpers, source/line lookup, and config access.
- Important symbols: `perf_trace_context_common_*`, `perf_sample_insn`, `perf_set_itrace_options`, `perf_sample_srcline`, `perf_sample_srccode`, `perf_config_get`, `PyInit_perf_trace_context`.
- Dependencies: Python C API plus many perf internals (`trace-event`, `event`, `symbol`, `thread`, `maps`, `session`, `srcline`, `srccode`); some methods gated by `HAVE_LIBTRACEEVENT`.
- Integration role: native backend for Python perf scripts that need context, decoded instructions, or source mapping.
- Risks: heavy dependency on internal perf structs and pointer capsules; `perf_config_get` blindly wraps returned string; source lookup depends on symbols/maps being available.
- Study notes: `perf_sample_src()` is the key bridge from sample IPs to source file/line/code in Python scripts.
