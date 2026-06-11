# Research: sources/bcc/libbpf-tools/syscount.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syscount.c`
User-space orchestrator for syscall counting. It parses interval/duration/top/cgroup/failure/latency/process/errno modes, resolves syscall names via `syscall_helpers`, loads CO-RE BTF, optionally seeds a cgroup fd map, then periodically drains and sorts the `data` hash map. Important study areas are `read_vals_batch()` vs `read_vals()` fallback logic and the explicit race comment around non-batch delete-based draining.
