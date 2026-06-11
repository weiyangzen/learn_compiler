# Research: sources/bpf-next/fs/afs/fsclient.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/fsclient.c`
- **Purpose:** XDR encode/decode layer and RPC call constructors for core AFS fileserver operations.
- **Key symbols:** Decoders `xdr_decode_AFSFid()`, `xdr_decode_AFSFetchStatus()`, `xdr_decode_AFSCallBack()`, `xdr_decode_AFSVolSync()`, plus many RPC builders such as `afs_fs_fetch_status()`, `afs_fs_fetch_data()`, `afs_fs_create_file()`, `afs_fs_rename()`, `afs_fs_store_data()`, `afs_fs_set_lock()`, `afs_fs_inline_bulk_status()`, `afs_fs_fetch_acl()`.
- **Dependencies/integration:** Consumed by the operation framework in `fs_operation.c`; decoded status/callback records are committed in `inode.c`; probe RPCs tie into `fs_probe.c`; lock completions feed `flock.c`.
- **Risks/study notes:** Padding, field widths, and operation variants matter: 32-bit vs 64-bit fetch/store/setattr paths are selected from server capability flags, and several server quirks are handled explicitly. The deliver-state machines are worth studying because they define how partial replies stream into page-cache or metadata consumers.
