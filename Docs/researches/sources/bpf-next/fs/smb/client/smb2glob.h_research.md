# Research: sources/bpf-next/fs/smb/client/smb2glob.h

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2glob.h`
Small shared SMB2 header defining compound-operation identifiers, request-chain flags, and the status-to-POSIX mapping record type.

Important symbols/configuration:
- `enum smb2_compound_ops`: operation IDs consumed by `smb2inode.c:smb2_compound_op()` for open/query/set/unlink/reparse workflows.
- `CHAINED_REQUEST`, `START_OF_CHAIN`, `END_OF_CHAIN`, `RELATED_REQUEST`: bit flags for chained read/request construction.
- `struct status_to_posix_error`: maps one SMB2 NT status to a Linux errno plus printable status string.

Dependencies:
- Kernel integer types only; designed as a low-level contract header shared by SMB2 client modules.

Integration role:
- Provides the common enum/struct ABI between compound-operation orchestration (`smb2inode.c`) and error mapping (`smb2maperror.c`).

Risks:
- Enum ordering is part of an internal protocol between callers and `smb2_compound_op()`. Reordering without audit would silently break switch dispatch.
- `status_string` is a mutable `char *`, not `const char *`, even though table entries are static.

Study notes:
- This file is mostly coordination glue; its meaning becomes clear when read alongside `smb2inode.c` and `smb2maperror.c`.
