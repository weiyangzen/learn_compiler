# Research: sources/bpf-next/fs/afs/yfsclient.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/yfsclient.c`
Purpose: large set of YFS file-server RPC encoders/decoders for fetch/store/status, create/remove/link/symlink/rename, locks, volume status, bulk status, and opaque ACLs. Important symbols include low-level XDR helpers (`xdr_encode_*`, `xdr_decode_YFS*`), `yfs_check_req()` buffer-size sanity check, and many `afs_call_type` tables that plug into generic `afs_operation` execution. Integration is deep with AFS vnode/volume state, netfs subrequests, protocol structs from `protocol_yfs.h`/`xdr_fs.h`, and downgrade feature-detection flags like `AFS_SERVER_FL_NO_RM2`; major risks are stateful unmarshalling, signed 100ns time conversion, and fallback behavior when servers reject newer opcodes.
