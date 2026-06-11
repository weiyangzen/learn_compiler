# Research: sources/bpf-next/fs/afs/afs.h

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/afs.h`
Purpose: common AFS protocol/client type definitions. Important symbols: size limits, `afs_fid`, callback structs, volume/file status structs, ACL bits, volume status/sync structs, and `AFS_BLOCK_SIZE`.
Integration role: shared protocol ABI and internal type contract across client components.
Study notes: several structs reflect XDR/protocol payloads (`afs_uuid__xdr`); `afs_file_status` carries both server and client mtime plus access masks and an abort code for bulk status paths.
