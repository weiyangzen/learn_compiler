# Research: sources/bpf-next/include/trace/events/bpf_test_run.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/bpf_test_run.h`
- Purpose: tracepoints for BPF self-test / test-run infrastructure, including a trigger tracepoint and a finish event that can optionally be writable.
- Important symbols/configuration: `bpf_trigger_tp` logs a nonce. `bpf_test_finish` is declared as an event class over `int *err`; `BPF_TEST_RUN_DEFINE_EVENT` maps to `DEFINE_EVENT_WRITABLE` when available, otherwise plain `DEFINE_EVENT`, and uses `sizeof(int)` as writable payload size.
- Dependencies/integration: depends on `linux/tracepoint.h` and `define_trace.h`. It is specifically designed to interact with the writable-tracepoint support paths in `bpf_probe.h`.
- Risks/study notes: the event prototype takes a pointer but stores dereferenced `*err`, so the actual writable-buffer contract depends on trace infrastructure matching that first-argument layout. This header is a good study companion to `bpf_probe.h`.
