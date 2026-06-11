# Research: sources/bpf-next/fs/btrfs/ordered-data.h

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/ordered-data.h`
- Purpose: ordered-extent type definitions, flags, and API declarations.
- Important symbols: `struct btrfs_ordered_sum`, `enum` flag bits for `btrfs_ordered_extent::flags`, masks `BTRFS_ORDERED_EXCLUSIVE_FLAGS` and `BTRFS_ORDERED_TYPE_FLAGS`, `struct btrfs_ordered_extent`, `struct btrfs_file_extent`, and the public ordered-data function prototypes.
- Dependencies: list/rbtree/refcount/completion/waitqueue infrastructure plus `async-thread.h`.
- Integration role: defines the state machine payload used by ordered write tracking. The flag documentation is especially important because many correctness assertions in `.c` depend on mutually exclusive type bits.
- Risks: fields like `num_bytes`, `ram_bytes`, `disk_num_bytes`, `offset`, and `bytes_left` have different meanings across regular, compressed, NOCOW, PREALLOC, and ENCODED cases; callers must populate them consistently.
- Study notes: read the flag comments first; they encode the key invariants used throughout `ordered-data.c`.
