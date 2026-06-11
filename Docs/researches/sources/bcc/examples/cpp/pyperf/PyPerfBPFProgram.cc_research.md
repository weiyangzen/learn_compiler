# Research: sources/bcc/examples/cpp/pyperf/PyPerfBPFProgram.cc

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/cpp/pyperf/PyPerfBPFProgram.cc`
- Purpose: embeds the eBPF C program used by the C++ `pyperf` example to sample Python stacks from running CPython processes via perf events and tail calls.
- Key symbols/config: duplicated ABI constants and structs (`OffsetConfig`, `PidData`, `Symbol`, `Event`) must stay layout-compatible with user space; maps are `state_heap`, `symbols`, `pid_config`, `progs`, `events`; `NUM_CPUS`, `__SYMBOLS_SIZE__`, and `PYTHON_STACK_PROG_IDX` are compile-time CFLAGS injected by user space.
- Integration/risk/study notes: `on_event()` resolves TLS/GIL/thread-state metadata, then `read_python_stack()` walks frames in bounded batches (`PYTHON_STACK_FRAMES_PER_PROG`, `PYTHON_STACK_PROG_CNT`) using a prog-array tail call; implementation is tightly coupled to CPython 3.6 offsets and glibc `pthread` internals (`0x310`, `0x10`, `0x08`), so Python/runtime/libc drift or unsupported arches will silently degrade or misread state.
