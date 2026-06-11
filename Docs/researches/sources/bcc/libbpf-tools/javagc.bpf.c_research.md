# Research: sources/bcc/libbpf-tools/javagc.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/javagc.bpf.c`
USDT-based BPF program for Java GC latency events. `gc_start()` records CPU, PID, and start time in `data_map` keyed by PID; `gc_end()` computes elapsed time, compares it to the global `time` threshold, and emits qualifying events through `perf_map`. Four USDT entry points map two logical begin/end handler pairs to HotSpot probe names. Dependencies are `bpf/usdt.bpf.h` and the shared `data_t` struct. Risks/study notes: state is keyed only by PID, so overlapping GC phases within one JVM process would collide; threshold variable `time` is in ns while user space supplies microseconds multiplied by 1000.
