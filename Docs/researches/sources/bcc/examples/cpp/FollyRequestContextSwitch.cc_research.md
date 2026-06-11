# Research: sources/bcc/examples/cpp/FollyRequestContextSwitch.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/FollyRequestContextSwitch.cc`
- Purpose: USDT example tracing Folly `request_context_switch_before` probes from a binary or PID.
- Important symbols/deps: embedded BPF reads two USDT arguments into `event_t` and emits to `BPF_PERF_OUTPUT(events)`; userspace sets up `ebpf::USDT`, `attach_usdt_all`, perf-buffer polling, and signal-driven cleanup.
- Integration/risk/study: depends on the target binary exposing the exact provider/probe name and argument ABI; userspace manually heap-allocates `ebpf::BPF`, which keeps lifecycle explicit but simplistic.
