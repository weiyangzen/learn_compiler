# Research: sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/SchedGui.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/SchedGui.py`
- Purpose: wxPython GUI for visualizing scheduling intervals and interacting with a `sched_tracer` provider.
- Important symbols: `RootFrame`, zoom/scroll helpers, rectangle painting, mouse/key handlers, `update_summary`.
- Dependencies: `wx` and an external `sched_tracer` object exposing `interval`, `nr_rectangles`, `fill_zone`, `mouse_down`, `set_root_win`.
- Integration role: visualization frontend reused by scheduler-trace-oriented Python scripts.
- Risks: Python 2 style arithmetic may produce floats for sizes in Python 3; painting and scrolling logic assumes large virtual canvases and direct redraws; no error handling around tracer callbacks.
- Study notes: this file is UI scaffolding rather than trace logic; integration contract is defined by `sched_tracer` method calls visible here.
