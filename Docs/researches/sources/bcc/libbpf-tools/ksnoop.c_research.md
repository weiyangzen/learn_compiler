# Research: sources/bcc/libbpf-tools/ksnoop.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/ksnoop.c`
User-space parser, BTF introspector, and pretty-printer for the generic ksnoop tracer. It supports `info` and `trace` commands, parses function specs like `func(arg, arg->member > 1, return)`, resolves function IP/module by scanning `/proc/kallsyms`, loads either vmlinux or module BTF, converts parameters and nested members into `struct value` descriptors, and writes per-trace templates into the `ksnoop_func_map` before attaching shared kprobe/kretprobe programs to each target function. `trace_handler()` reconstructs recorded values using `btf_dump__dump_type_data`, respecting whether the event came from entry, return, or stashed mixed mode. Dependencies include libbpf BTF APIs, the generated skeleton, and the trace ABI from `ksnoop.h`. Risks/study notes: `p_warn` is defined with `WARNING` although the enum uses `WARN`, which looks like a compile bug in the visible code; parser behavior mutates input strings and is strict about syntax; stack mode chains traces by matching previous/next function IPs rather than call-site addresses.
