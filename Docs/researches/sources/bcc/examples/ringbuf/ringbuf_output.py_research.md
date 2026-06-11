# Research: sources/bcc/examples/ringbuf/ringbuf_output.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/ringbuf/ringbuf_output.py`
- Purpose: demonstrates `BPF_RINGBUF_OUTPUT` with direct `ringbuf_output()` from a tracepoint.
- Key symbols/config: tracepoint `syscalls:sys_enter_openat`, `struct event` with filename/dfd/flags/mode, Python `open_ring_buffer(callback)` and formatted printing.
- Integration/risk/study notes: compact example contrasting ring buffer APIs with perf buffers; filename is truncated to 16 bytes.
