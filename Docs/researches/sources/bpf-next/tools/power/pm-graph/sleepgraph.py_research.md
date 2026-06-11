# Research: sources/bpf-next/tools/power/pm-graph/sleepgraph.py

Source group: `group-004566-ad41d61ccd3c`
Grouped report: `Docs/researches/groups/group-004566-ad41d61ccd3c_research.md`

## `sources/bpf-next/tools/power/pm-graph/sleepgraph.py`
- Purpose: monolithic suspend/resume capture and analysis tool. It can execute a suspend or arbitrary command, collect `dmesg`/ftrace/kprobe data, parse phase and device timing, and emit interactive HTML timelines plus summary pages.
- Core state container: `SystemValues` is effectively the global configuration/runtime singleton (`sysvals`). It owns paths into sysfs/tracing, mode flags (`usecallgraph`, `usetraceevents`, `usedevsrc`, `useprocmon`), kprobe definitions, output paths, RTC wake setup, config parsing, and many host capability checks.
- Primary parsing/data model:
  - `Data` models one test run: phase map, device/action blocks, timing anchors (`tKernSus`, `tSuspended`, `tResumed`, `tKernRes`), error extraction, device grouping, topology generation, and timeline normalization.
  - `FTraceLine` parses one ftrace line into call/return/event/kprobe semantics.
  - `FTraceCallGraph` reconstructs nested function-graph traces, repairs some depth mismatches, and attaches graphs to device callbacks.
  - `DevFunction`, `DevProps`, `DeviceNode`, `DevItem`, `Timeline`, `TestProps`, `TestRun`, `ProcessMonitor` support per-device function overlays, metadata, HTML layout, stamped log parsing, and optional process activity capture.
- Capture pipeline:
  - `runTest()` initializes logs/ftrace, optionally mutates runtime PM/display/debug sysfs knobs, calls `executeSuspend()`, then `processData()`.
  - `executeSuspend()` arms RTC wake, writes trace markers, optionally uses `turbostat`, writes `/sys/power/state`, captures post-resume wifi/network/FPDT/platform info, and persists raw logs.
  - `processData()` chooses primary parsing from trace events (`parseTraceLog`) or legacy dmesg (`loadKernelLog` + `parseKernelLog`), then renders HTML with `createHTML`.
- HTML/report generation:
  - `createHTML()` renders the main device timeline, phase colors, kernel error markers, optional process/kprobe overlays, hidden raw logs, and optional callgraph accordion sections.
  - `createHTMLSummarySimple`, `createHTMLDeviceSummary`, and `createHTMLIssuesSummary` build aggregate reports from generated HTML files; `data_from_html()` re-scrapes generated HTML to feed those summaries.
- Important configuration/build/runtime touchpoints: kernel tracing files under `/sys/kernel/tracing` or legacy `/sys/kernel/debug/tracing`, `/sys/power/*`, ACPI FPDT via `/sys/firmware/acpi/tables/FPDT`, `/dev/mem`, RTC sysfs, and optional userland helpers (`turbostat`, `mcelog`, `lspci`, `lsusb`, `netfix`).
- Integration role: this is both the CLI entrypoint and the full analysis engine. The `__main__` block parses extensive CLI/config-file options, supports rerun/summary modes, and can operate purely on saved logs without re-suspending the system.
- Risks and sharp edges:
  - Heavy use of mutable global state; most helpers read/write `sysvals`, making behavior order-dependent.
  - Many privileged `shell=True` calls and direct sysfs writes; failures can partially alter system state.
  - Parsing is regex-heavy and tailored to specific trace/dmesg formats, so kernel format drift can silently degrade results.
  - Some broad `except:` blocks suppress diagnostics.
  - `configFromFile()` appears to set `callloop-maxlen` into `callloopmaxgap` instead of `callloopmaxlen`, likely a bug in config handling.
  - HTML generation writes raw strings from logs into markup/JS with limited escaping; output correctness depends on log contents.
- Study notes: start with `SystemValues`, then `parseTraceLog()` and `createHTML()`. Those three define most of the tool’s real behavior. Legacy flow (`parseKernelLog`) matters only when trace events are unavailable.
