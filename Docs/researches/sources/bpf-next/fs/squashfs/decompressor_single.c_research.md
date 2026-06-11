# Research: sources/bpf-next/fs/squashfs/decompressor_single.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/decompressor_single.c`
- Purpose: simplest thread-op implementation: a single shared decompressor instance serialized by mutex.
- Important symbols: `struct squashfs_stream { stream, mutex }`; `squashfs_decompress()` wraps backend decompression under the mutex; `squashfs_decompressor_single` exports ops.
- Dependencies: mutexes and codec backend ops.
- Integration role: baseline decompression mode and fallback default in `super.c` when `CONFIG_SQUASHFS_DECOMP_SINGLE` is selected.
- Risks: obvious contention point on parallel reads; correctness is simpler because stateful backend streams never run concurrently.
- Study notes: this mode also frees `comp_opts` immediately after stream creation.
