# Research: sources/bpf-next/tools/perf/scripts/python/gecko.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/gecko.py`
- Purpose: convert perf samples into Firefox Gecko Profile Format and either save JSON or launch `profiler.firefox.com` against a locally served file.
- Important symbols/config: `Thread` dataclass interns strings, frames, and stacks into Gecko tables; `Frame`, `Stack`, and `Sample` mirror Gecko schema rows; globals like `tid_to_thread`, `CATEGORIES`, `start_time`, and `output_file` hold run state. CLI options: `--user-color`, `--kernel-color`, `--save-only`.
- Dependencies: perf trace utilities (`perf_trace_context`, `Core`), `http.server`, `webbrowser`, `urllib.parse`, `dataclasses`, `typing`, and a local shell call to `uname -op` for `PRODUCT`.
- Integration role: `process_event()` consumes perf events and appends per-thread stack samples; `trace_begin()` optionally starts a local HTTP server; `trace_end()` serializes the final Gecko JSON and writes/serves it.
- Risks: local serving is hard-coded to port `8000`, so port conflicts are likely. The HTTP server thread is started but not explicitly shut down. Category detection is string-heuristic-based (`kallsyms`, `/vmlinux`, `.ko)`), so kernel/user classification is approximate.
- Study notes: stack interning is the core size-reduction mechanism; `_intern_stack()` uses a string key even though the comment describes tuple semantics. If no callchain exists, the exporter falls back to a single `symbol/dso` frame. The browser-launch path writes `gecko_profile.json` into the current directory and opens profiler.firefox.com with a localhost URL.
