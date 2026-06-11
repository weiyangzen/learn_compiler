# Research: sources/bpf-next/fs/btrfs/async-thread.h

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/async-thread.h`
- Purpose: interface definition for the Btrfs async work subsystem.
- Key symbols: callback types `btrfs_func_t` and `btrfs_ordered_func_t`, `struct btrfs_work` with embedded `work_struct`, ordered-list link, queue owner pointer, and flags; exported APIs for allocation, queueing, flushing, destruction, and owner/congestion queries.
- Integration/study notes: callers are expected to treat everything below `func`/`ordered_func` in `struct btrfs_work` as internal state. This header defines the contract that `async-thread.c` enforces: normal work may free itself immediately, while ordered work must respect the extra completion/free callback phase.
