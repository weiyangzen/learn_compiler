# Research: sources/bcc/src/cc/api/BPF.cc

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/api/BPF.cc`
Main C++ high-level API implementation for compiling programs, attaching probes, managing perf buffers/events, symbol resolution, and USDT lifecycle. Key symbols are `BPF`, `USDT`, `StatusTuple`, helper functions like `uprobe_ref_ctr_supported`, `sanitize_str`, and event-name generation (`get_kprobe_event`, `get_uprobe_event`); it depends on `BPFModule`, low-level libbpf/bcc attach helpers, ELF/symbol helpers, `TableStorage`, and USDT internals. Integration role is the public ergonomic wrapper over libbcc internals for C++ users. Notable risks: `detach_all_uprobes_for_binary()` erases from `uprobes_` while range-iterating the same map, which is invalid; `detach_tracepoint_event()` intentionally does not detach kernel state because underlying helper is a stub; event-name shortening relies on `std::hash<std::string>`, which is implementation-defined and not a stable ABI identifier.
