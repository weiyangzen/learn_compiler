# Research: sources/bcc/libbpf-tools/opensnoop.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/opensnoop.bpf.c`
- **Purpose:** eBPF tracer for `open`, `openat`, and `openat2`, with filters and optional full-path enrichment.
- **Important symbols/configuration:** Ro-data filters include target pid/tgid/uid, failed-only mode, and `full_path`. `start` stores per-thread `args_t` from syscall entry. `trace_exit()` builds an `event`, copies the filename, infers `mode` relevance from open flags, captures two user return addresses via `bpf_get_stack()`, and optionally appends cwd path segments using `bpf_getcwd()`.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h`, `opensnoop.h`, and `path_helpers.bpf.h`. Integration role is event production for a rich userspace printer. Risks include partial/relative path reconstruction rather than canonical absolute paths, user-stack capture limited to two callers, and reliance on static buffer layout in `struct full_path`.
