# Research: sources/bpf-next/fs/squashfs/decompressor_multi_percpu.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/decompressor_multi_percpu.c`
- Purpose: thread-op implementation with one decompressor per CPU, protected by `local_lock_t`.
- Important symbols: per-CPU `struct squashfs_stream { stream, lock }`; `squashfs_decompressor_create()` allocates and initializes all possible CPUs; `squashfs_decompressor_percpu` exports ops.
- Dependencies: percpu allocator/APIs, local locks, backend codec ops.
- Integration role: lower-contention alternative to the shared pool in `decompressor_multi.c`, with fixed upper bound `num_possible_cpus()`.
- Risks: all possible CPUs are provisioned at mount time, so memory footprint scales with CPU count. Locking is per-CPU, not global, so misuse of current-CPU assumptions would be dangerous.
- Study notes: comp-options are freed once all per-CPU streams are created because each backend instance gets initialized from the same parsed options.
