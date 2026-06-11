# Research: sources/bcc/libbpf-tools/ksnoop.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/ksnoop.bpf.c`
Generic kprobe/kretprobe tracing engine driven by trace specifications stored in a per-CPU hash map. It maintains a per-task synthetic function stack (`ksnoop_func_stack`) to recover function IPs on kretprobe return and to implement stack-mode sequencing across multiple traced functions; `ksnoop_func_map` stores `struct trace` templates keyed by function IP. `ksnoop()` loads the matching trace spec, enforces PID and predicate filters, reads entry/return arguments or members into a packed buffer, supports stashing partial data when predicates mix entry and return values, and emits perf events through `ksnoop_perf_map`. Dependencies are the ABI/types in `ksnoop.h` and CO-RE register helpers. Risks/study notes: buffer use is carefully bounded but truncated reads are possible; only kernel memory reads are attempted (`bpf_probe_read_kernel`), so user pointers are intentionally not decoded; function-stack bookkeeping is subtle and central to both kretprobe IP recovery and stack-mode semantics.
