# Research: sources/bpf-next/fs/squashfs/decompressor_multi.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/decompressor_multi.c`
- Purpose: thread-op implementation that allows multiple decompressor instances with dynamic allocation and a shared free-list.
- Important symbols: `struct squashfs_stream` holds shared `comp_opts`, mutex, available stream list, wait queue; `get_decomp_stream()` allocates or waits; `put_decomp_stream()` returns a stream; `squashfs_decompressor_multi` exports thread ops.
- Dependencies: list API, mutexes, wait queues, `msblk->decompressor->init/free/decompress`.
- Integration role: selected either at compile time or through `threads=` mount policy; used by `block.c` through `msblk->thread_ops`.
- Risks: concurrency and allocation-pressure path is subtle. When allocation fails or max count is reached, callers wait for list non-emptiness. `max_thread_num` bounds decompressor proliferation.
- Study notes: maximum default concurrency is `num_online_cpus() * 2`, motivated by overlapping CPU decompression with pending I/O.
