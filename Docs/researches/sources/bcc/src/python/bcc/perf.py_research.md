# Research: sources/bcc/src/python/bcc/perf.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/perf.py`
- Purpose: defines Python `ctypes` layout for `perf_event_attr` and simple helpers to open perf events via raw syscalls.
- Important symbols/configuration: nested unions mirror Linux perf ABI; `Perf.perf_event_attr.__init__()` hardcodes `size = 120` (`PERF_ATTR_SIZE_VER6`); constants include `NR_PERF_EVENT_OPEN = 298`, selected `PERF_TYPE_*`, `PERF_SAMPLE_RAW`, and ioctl numbers.
- Dependencies: libc `syscall`/`ioctl`; CPU enumeration from `.utils.get_online_cpus`.
- Integration role: used directly for opening tracepoint/custom perf events and indirectly by `libbcc.py` to supply the `perf_event_attr` type for raw perf attach wrappers.
- Risks: syscall number is explicitly “x86 specific”; hardcoded struct size/version can age badly; `_open_for_cpu()` never returns the opened FD and only enables events, so these helpers are for setup side effects rather than managed lifetime; warning-only `__setattr__` catches misspelled fields late.
- Study notes: `perf_event_open()` configures `sample_type = PERF_SAMPLE_RAW`, sets `freq` mode when requested, applies a tracepoint filter `"common_pid == -17"` for tracepoints, and enables once per online CPU.
