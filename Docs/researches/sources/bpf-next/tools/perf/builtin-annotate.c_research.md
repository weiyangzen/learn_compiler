# Research: sources/bpf-next/tools/perf/builtin-annotate.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-annotate.c`
- Purpose: implements `perf annotate`, processing `perf.data`, resolving symbols/DSOs, building histograms, and rendering annotated assembly/source or data-type views.
- Important symbols/config: `struct perf_annotate` carries UI mode, filtering, CPU bitmap, branch-stack/data-type toggles; `process_sample_event()` resolves samples then feeds `evsel__add_sample()`; branch-aware flow uses `process_branch_stack()` and `process_branch_callback()`; `hists__find_annotations()` drives TUI/stdio/GTK rendering; `cmd_annotate()` parses a large option surface and wires `perf_tool` callbacks.
- Dependencies: broad perf core stack: session/event/evsel/hists/symbol/machine/annotate modules, optional GTK/SLang/libdw/libtraceevent, dynamic `dlsym()` hooks for GTK annotate functions.
- Integration role: one of perf’s major analysis commands; turns processed sample data into per-symbol annotated views and supports event groups, branch stack enrichment, instruction tracing synthesis, and data-type profiling.
- Risks: symbol filtering can delete symbols from a DSO RB tree in `evsel__add_sample()`, which is effective but intrusive; many behaviors depend on optional build flags and runtime UI mode; cleanup intentionally skips `perf_session__delete()` in non-debug builds to reduce exit time, so lifetime assumptions differ by build type.
- Study notes: the code is a good reference for perf command setup patterns: parse options, initialize annotation/symbol subsystems, configure a `perf_tool`, create `perf_session`, process events, then post-process hists for UI.
