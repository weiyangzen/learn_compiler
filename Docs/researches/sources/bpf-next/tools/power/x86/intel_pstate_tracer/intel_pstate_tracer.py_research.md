# Research: sources/bpf-next/tools/power/x86/intel_pstate_tracer/intel_pstate_tracer.py

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel_pstate_tracer/intel_pstate_tracer.py`
- Purpose: standalone tracing/plotting utility for `intel_pstate`. It either consumes an existing trace file or enables kernel tracing, captures `pstate_sample` events, converts them into CSV, and emits many PNG plots via gnuplot.
- Important symbols/config: `MAX_CPUS = 256`, CSV column indices `C_*`, trace controls (`trace_file`, `interval`, `memory`), parser `read_trace_data()`, CSV fan-out `split_csv()`, and plotters like `plot_perf_busy()`, `plot_pstate_cpu()`, `plot_frequency_cpu()`.
- Dependencies: Python modules `Gnuplot`, `numpy`, `decimal`, and shell tools invoked through `subprocess.check_output()` / `os.system()`. Runtime integration depends on `/sys/kernel/tracing/...` files and the kernel `power/pstate_sample` tracepoint format.
- Integration role: separate from the ISST C tool; it lives in the same `tools/power/x86` family as an analysis/debug utility for `intel_pstate`, not as part of the speed-select backend.
- Risks: trace parsing is regex-based and tightly coupled to the event text layout, so kernel format changes can silently break output. Many operations shell out (`ls`, `sed`, `grep`) instead of using Python APIs. CPU masks only support comma-separated explicit IDs, not ranges. It assumes at most 256 CPUs and imports `from numpy import *`, which obscures namespace boundaries.
- Study notes: the end-to-end flow is `cleanup_data_files()` -> optional trace enable/capture -> `read_trace_data()` -> `split_csv()` -> plotting. The derived metrics are simple: load from `mperf/tsc`, `freq_ghz` from the trace field, and a sanity-check `tsc_ghz` from elapsed sample duration.
