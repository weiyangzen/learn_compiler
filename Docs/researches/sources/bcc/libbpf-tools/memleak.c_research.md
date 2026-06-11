# Research: sources/bcc/libbpf-tools/memleak.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/memleak.c`
- **Purpose:** Full-featured userspace controller for `memleak`, handling CLI parsing, child-process orchestration, BPF configuration, symbolization, and periodic reporting.
- **Important symbols/configuration:** Large `env` controls kernel vs userspace tracing, min/max sizes, age pruning, sampling, stack limits, allocator object/symbol prefix, and combined-vs-detailed reporting. `fork_sync_exec()` plus `eventfd` coordinates tracing a spawned command before `exec()`. `attach_uprobes()` wires the allocator symbol set, with relaxed failure rules for optional/deprecated allocators.
- **Dependencies/integration/risks:** Depends on `memleak.skel.h`, `trace_helpers.h`, optional `blazesym`, and libbpf map mutation APIs. Integration role is substantial: it writes rodata, resizes stack maps, disables incompatible tracepoints, aggregates BPF map contents into sortable `struct allocation` arrays, and prints symbolized stacks. Risks/study notes: `env.command`, `env.object`, and prefixes are fixed small buffers that can truncate inputs; allocation grouping in `print_outstanding_allocs()` is `O(n^2)` in distinct-stack count; attached-probe naming has a likely typo in the jemalloc path (`mremap` attaches using `mmap_enter/mmap_exit`); and `execl(command, command, NULL)` executes only absolute/path-valid binaries with no shell parsing.
