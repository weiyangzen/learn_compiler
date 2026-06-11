# Research: sources/bpf-next/tools/power/x86/amd_pstate_tracer/amd_pstate_trace.py

Source group: `group-004566-ad41d61ccd3c`
Grouped report: `Docs/researches/groups/group-004566-ad41d61ccd3c_research.md`

## `sources/bpf-next/tools/power/x86/amd_pstate_tracer/amd_pstate_trace.py`
- Purpose: AMD P-State trace post-processor and capture wrapper. It reuses the sibling `intel_pstate_tracer` module to collect or parse trace data, emit CSVs, and generate gnuplot PNG graphs for frequency, desired performance, and load.
- Key dependencies:
  - External Python modules: `Gnuplot`, `numpy`, `decimal`.
  - Sibling module: `intel_pstate_tracer` imported as `ipt` from `../intel_pstate_tracer`.
  - Kernel tracing endpoint: `/sys/kernel/tracing/events/amd_cpu/enable`; live capture reads `/sys/kernel/tracing/trace`.
- Data layout: fixed CSV column indices (`C_CPU` … `C_COMM`) define the schema consumed by plotting commands. `cleanup_data_files()` seeds `cpu.csv` with the header row.
- Main parsing path: `read_trace_data()` regex-parses each trace line for CPU id, timestamps, min/des/max perf, freq, `mperf`, `aperf`, and `tsc`. It computes:
  - per-CPU elapsed interval from `last_sec_cpu`/`last_usec_cpu`
  - load as `mperf * 100 / tsc`
  - frequency in GHz from traced `freq`
  - then appends normalized rows via `store_csv()`
  - finally splits the master CSV into per-CPU files using `ipt.split_csv()`
- Plotting functions:
  - `plot_per_cpu_freq`, `plot_per_cpu_des_perf`, `plot_per_cpu_load` generate one PNG per CPU.
  - `plot_all_cpu_frequency`, `plot_all_cpu_des_perf`, `plot_all_cpu_load` build combined plots by shelling out to `ls cpu???.csv | sed ...` and feeding the result into gnuplot.
- CLI/runtime behavior:
  - `-t` uses an existing trace file.
  - `-i` records live trace data for the given interval by enabling/disabling the AMD trace event.
  - `-c` restricts to specific CPUs via `cpu_mask`.
  - `-n` names the output subdirectory under `results/`.
  - `-m` sets trace buffer size for live capture.
- Integration role: this is a thin AMD-specific front-end over shared Intel tracer helpers. It relies on `ipt` for help text, trace buffer setup/cleanup, gnuplot defaults, CSV splitting, and file ownership fixes.
- Risks and sharp edges:
  - Extremely format-sensitive single regex; any kernel trace format change breaks parsing.
  - Uses `from numpy import *`, globals, and top-level execution, so it is script-oriented rather than library-safe.
  - Live capture path and signal handling depend on successful cleanup through `ipt`; failures may leave tracing enabled or buffers uncleared.
  - Combined plot generation uses `shell=True` pipelines for filename discovery.
  - Load calculation uses traced `mperf/tsc` directly; correctness depends on event semantics from the unavailable producer.
- Study notes: read `read_trace_data()` first, then the live-capture block near the bottom, then inspect the shared `intel_pstate_tracer` module to understand helper semantics and expected trace format.
