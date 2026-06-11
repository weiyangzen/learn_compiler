# Research: sources/bpf-next/fs/nfs/nfs4xdr.c

Source group: `group-003614-cde3434e5fcc`
Grouped report: `Docs/researches/groups/group-003614-cde3434e5fcc_research.md`

## `sources/bpf-next/fs/nfs/nfs4xdr.c`
Purpose: client-side XDR marshaling/unmarshaling for NFSv4 COMPOUND RPCs. This file is the protocol glue between in-kernel NFS request structs and on-the-wire NFSv4/NFSv4.1/NFSv4.2 encodings, including pNFS, sessions, ACLs, security labels, and layout operations.

Important symbols/configuration:
- The large `*_maxsz` macro set computes per-op encode/decode word budgets and compound budgets such as `NFS4_enc_open_sz`; these feed `rpc_procinfo.p_arglen/.p_replen` and reply-page sizing.
- `struct compound_hdr` tracks COMPOUND status, op count, tag, expected reply words, and minor version.
- Core encode helpers: `encode_compound_hdr`, `encode_op_hdr`, `encode_nops`, `encode_attrs`, `encode_sequence`, plus many per-op encoders like `encode_open`, `encode_layoutget`, `encode_create_session`.
- Core decode helpers: `decode_compound_hdr`, `decode_op_hdr`, attribute decoders (`decode_attr_*`), and per-op decoders like `decode_open`, `decode_read`, `decode_layoutget`.
- `nfs41_maxwrite_overhead`, `nfs41_maxread_overhead`, `nfs41_maxgetdevinfo_overhead` expose transport overhead calculations; `nfs41_maxgetdevinfo_overhead` is exported.
- `nfs4_procedures[]` and `nfs_version4` register the operation table. `PROC40/41/42` gate entries by `CONFIG_NFS_V4_0` and `CONFIG_NFS_V4_2`; `#include "nfs42xdr.c"` pulls v4.2 support inline.

Dependencies/integration role:
- Depends heavily on SunRPC XDR primitives (`xdr_stream_*`, `xdr_inline_decode`, `xdr_read_pages`, `rpc_prepare_reply_pages`) and NFS internal/session/pNFS headers (`nfs4session.h`, `pnfs.h`, `internal.h`).
- Integrates with seqid/session slot machinery: many encode/decode paths increment seqids or validate returned `sessionid`, `slotid`, and `seq_nr`.
- Integrates with idmapping (`nfs_map_uid_to_name`, `nfs_map_name_to_uid`), security labels, ACL transport, and page-backed bulk data for READ/WRITE/READDIR/LAYOUTGET/GETDEVICEINFO.

Risks:
- Correctness depends on exact XDR length accounting; macro mis-sizing or `hdr.replen` drift can break reply page preparation or truncate variable-length payloads.
- Several encode paths use `BUG()`/`BUG_ON()` or `WARN_ON_ONCE`, so malformed internal state can crash or at least hard-fail instead of degrading gracefully.
- Attribute decode is strict about bitmap ordering and attribute lengths; unexpected server output often becomes `-EIO`/`-EREMOTEIO`.
- Some decoders intentionally ignore extra server data after first relevant item, e.g. multiple pNFS layout types or multiple `LAYOUTGET` entries.
- There are visible legacy edges/typos in comments and logging; this is protocol-critical code with high maintenance burden.

Study notes:
- Read it in layers: helpers, per-op encode/decode, then top-level `nfs4_xdr_enc_*` / `nfs4_xdr_dec_*`, then `nfs4_procedures[]`.
- Track one representative flow end-to-end, such as OPEN or READDIR, to understand how compound sequencing, filehandles, attributes, and reply pages fit together.
- For attribute handling, focus on `encode_attrs`, `decode_getfattr_attrs`, and `verify_attr_len`; they centralize most metadata complexity.
- For NFSv4.1 sessions/pNFS, focus on `encode/decode_sequence`, `encode/decode_create_session`, `encode/decode_layout*`, and `encode/decode_getdeviceinfo`.
