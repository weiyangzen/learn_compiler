# Research: sources/bpf-next/fs/xfs/libxfs/xfs_symlink_remote.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_symlink_remote.h`
Purpose: declares remote symlink encode/decode/verification/truncate APIs.

Important symbols/configuration:
- Exposes block-count, header encode/check, local-to-remote conversion, shortform verification, remote read/write, and truncate helpers.
- Function signatures make explicit the transaction-bound nature of writes/truncation and the owner/offset metadata required for CRC headers.

Dependencies/integration:
- Used by inode/symlink code paths that decide between inline and remote symlink storage.

Risks:
- The API exposes `owner` separately from `ip` for writes; callers must pass the correct inode number or headers will not verify later.

Study notes:
- This header is thin; all interesting format policy lives in the C file.
