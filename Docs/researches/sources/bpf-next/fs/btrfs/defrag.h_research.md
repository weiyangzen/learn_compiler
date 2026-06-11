# Research: sources/bpf-next/fs/btrfs/defrag.h

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/defrag.h`
- Purpose: public interface for Btrfs defrag and auto-defrag support.
- Important symbols/config:
  - Exposes `btrfs_defrag_file()`, auto-defrag init/exit, inode queue management, and `btrfs_defrag_root()`.
  - `btrfs_defrag_cancelled()` is an inline cancellation hook based on `signal_pending(current)`.
- Dependencies:
  - Forward-declares the main Btrfs/fs types needed by callers; intentionally lightweight.
- Integration role:
  - Serves as the narrow API between defrag implementation and the rest of the filesystem.
  - Lets callers distinguish file-data defrag, background auto-defrag orchestration, and metadata-root defrag.
- Risks:
  - Cancellation semantics are signal-driven only at this layer; callers must structure loops to check and unwind correctly.
- Study notes:
  - The header is thin; most operational meaning comes from the `btrfs_ioctl_defrag_range_args` contract and the implementation in `defrag.c`.
