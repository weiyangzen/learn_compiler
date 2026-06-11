# Research: sources/bpf-next/kernel/bpf/stackmap.c

Source group: `group-003905-bca6179c9bcd`
Grouped report: `Docs/researches/groups/group-003905-bca6179c9bcd_research.md`

## `sources/bpf-next/kernel/bpf/stackmap.c`

Implements the BPF stack trace map type and stack-collection helpers used by BPF programs. The map stores deduplicated stack traces in hash buckets backed by preallocated `struct stack_map_bucket` objects from a per-CPU freelist; `struct bpf_stack_map` ties together generic `bpf_map`, bucket array, element arena, and freelist.

Key allocation/configuration logic lives in `stack_map_alloc()`: it validates `map_flags` against `STACK_CREATE_FLAG_MASK`, enforces `key_size == 4`, value-size alignment, and `sysctl_perf_event_max_stack` limits, rounds `max_entries` up to a power-of-two bucket count, allocates callchain buffers with `get_callchain_buffers()`, and preallocates element storage via `prealloc_elems_and_freelist()`. `stack_map_use_build_id()` and `stack_map_data_size()` switch between raw `u64` IP stacks and `struct bpf_stack_build_id` payloads.

Stack acquisition and deduplication center on `__bpf_get_stackid()` and `__bpf_get_stack()`. `__bpf_get_stackid()` hashes the post-skip frames, optionally resolves build IDs with `stack_map_get_build_id_offset()`, compares against an existing bucket, and either returns an existing ID, rejects collisions unless `BPF_F_REUSE_STACKID` is set, or installs a new bucket with `xchg`. Helper entry points include `bpf_get_stackid`, `bpf_get_stackid_pe`, `bpf_get_stack`, `bpf_get_stack_sleepable`, `bpf_get_task_stack`, `bpf_get_task_stack_sleepable`, and `bpf_get_stack_pe`, which vary by context source and whether faults are allowed.

Dependencies are broad: perf callchains, stacktrace helpers, build ID parsing, VMAs and `mmap_read_trylock`, per-CPU freelists, and BPF map infrastructure. Integration role is dual: it defines `stack_trace_map_ops` for map syscalls/program access, and it provides helper implementations that populate those maps or raw user buffers.

Risks visible here are collision/overwrite behavior and context sensitivity. Non-build-id mode compares only raw IP arrays; build-id mode may fall back per-frame or globally to raw IP reporting when `mmap` locking or build-ID lookup fails. Bucket replacement uses a single bucket per hash slot, so collisions are handled by reuse-or-error rather than chaining. Study notes: separate the map lifecycle (`alloc/free/extract/delete`) from stack helper semantics, and pay attention to the sleepable vs non-sleepable `may_fault` split.
