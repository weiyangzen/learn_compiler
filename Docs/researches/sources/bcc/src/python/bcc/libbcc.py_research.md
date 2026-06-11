# Research: sources/bcc/src/python/bcc/libbcc.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/libbcc.py`
- Purpose: `ctypes` ABI layer for `libbcc.so.0`, plus Python-side struct/union/callback definitions shared by higher-level modules.
- Important symbols/configuration: `lib = ct.CDLL("libbcc.so.0", use_errno=True)`; many `restype`/`argtypes` declarations for module creation, map syscalls, probe attach/detach, symbol resolution, perf buffers, ringbufs, BPF test run, and USDT enumeration.
- Dependencies: imports `Perf` from `.perf` for the perf-event-attr ctype, creating a tight ABI dependency between these modules.
- Integration role: every high-level module routes kernel/libbcc operations through this file; it is the canonical source for callback signatures such as `_RAW_CB_TYPE`, `_LOST_CB_TYPE`, `_RINGBUF_CB_TYPE`, `_SYM_CB_TYPE`, `_USDT_CB`, `_USDT_PROBE_CB`.
- Risks: several functions set `.argtype` instead of `.argtypes` (`bpf_prog_attach`, `bpf_prog_detach2`, `bpf_attach_perf_event`, `bpf_attach_perf_event_raw`, `bpf_close_perf_event_fd`), so ctypes argument checking is likely not applied for those calls; wrapper coverage is uneven relative to later Python usage (`table.py` calls `lib.bpf_lookup_and_delete` but this declaration is not visible here); ABI drift in any struct layout will break callers silently.
- Study notes: `bcc_symbol`, `bcc_stacktrace_build_id`, `bcc_symbol_option`, USDT structs, and `bpf_test_run_opts` are the most important shared layouts; this file is the boundary to inspect first when debugging bad ctypes conversions or errno handling.
