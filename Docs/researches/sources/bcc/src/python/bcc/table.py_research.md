# Research: sources/bcc/src/python/bcc/table.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/table.py`
- Purpose: Python object model for BPF map types, including common CRUD, batch APIs, histograms, perf buffers, ring buffers, per-CPU maps, stack traces, and special map wrappers.
- Important symbols/configuration: `BPF_MAP_TYPE_*` constants and `map_type_name`; `Table()` factory dispatches on runtime map type; `TableBase` implements `MutableMapping`-style access plus batch operations; specialized classes include `PerfEventArray`, `PerCpuHash`, `PerCpuArray`, `StackTrace`, `RingBuf`, `QueueStack`.
- Dependencies: core ABI calls from `.libbcc`; CPU helpers from `.utils`; ctypes; standard libs for errors/printing/platform checks.
- Integration role: `BPF.get_table()` in `__init__.py` instantiates these wrappers from libbcc metadata; tool scripts typically interact with BPF maps through this layer.
- Risks: batch iteration has concurrency-sensitive termination logic and may stop early under heavy concurrent updates; `QueueStack.pop()` uses `lib.bpf_lookup_and_delete`, but that wrapper is not declared in visible `libbcc.py`; `PerfEventArray` and `RingBuf` rely on stored callback references to avoid GC issues; some classes intentionally make delete a zero-write rather than real deletion, which is semantically subtle.
- Study notes: `_get_event_class()` reconstructs perf/ringbuf event ctypes from libbcc field metadata; per-CPU maps pad integer leaf types to 8-byte kernel ABI alignment; histogram printers assume particular key layouts and include a padding workaround for secondary-key structs.
