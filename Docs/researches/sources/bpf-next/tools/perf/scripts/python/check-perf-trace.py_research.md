# Research: sources/bpf-next/tools/perf/scripts/python/check-perf-trace.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/check-perf-trace.py`
- Purpose: Python analogue of the Perl trace self-test/example script.
- Important symbols: `irq__softirq_entry`, `kmem__kmalloc`, `trace_unhandled`, `print_uncommon`, `print_unhandled`, global `unhandled`.
- Dependencies: imports `Core` helpers and native `perf_trace_context`; extends `sys.path` from `PERF_EXEC_PATH`.
- Integration role: validation/example for Python perf scripting support and handler signatures.
- Risks: environment-dependent import path construction; output-only verification; `trace_end` prints only unhandled events, unlike Perl version’s explicit begin/end text.
- Study notes: demonstrates the Python naming convention that maps `foo:bar` tracepoints to `foo__bar` handler names.
