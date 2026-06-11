# Research: sources/bcc/libbpf-tools/gethostlatency.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/gethostlatency.c`
User-space loader and event printer for libc DNS-related latency tracing. It resolves the target libc either from `-l` or by scanning `/proc/.../maps`, then attaches six uprobes/uretprobes total for `getaddrinfo`, `gethostbyname`, and `gethostbyname2` using ELF symbol offsets. The main loop is a perf-buffer poll with `handle_event()` formatting timestamps, PID, comm, latency in ms, and host. Dependencies include CO-RE BTF helpers, uprobe symbol helpers, and the generated skeleton. Risks/study notes: `get_libc_path()` relies on libc filename patterns like `libc-*.so` or `libc.so.*`; manual `strdup()` of `-l` is never freed; link management is explicit via a six-element `links[]` array rather than skeleton-owned autolinks.
