# Research: sources/bpf-next/fs/nfs/callback_xdr.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/callback_xdr.c`
- Purpose: decodes incoming NFSv4 callback COMPOUND requests, dispatches operations, and encodes per-op/compound replies.
- Important symbols: decoders (`decode_compound_hdr_arg()`, `decode_getattr_args()`, `decode_layoutrecall_args()`, `decode_cb_sequence_args()`), encoders (`encode_getattr_res()`, `encode_cb_sequence_res()`), dispatcher `process_op()`, and top-level `nfs4_callback_compound()`.
- Dependencies: XDR stream helpers, callback op table `callback_ops[]`, service procedure tables `nfs4_callback_procedures1[]`, and callback handlers from `callback_proc.c`.
- Integration role: this file is the wire-format boundary for callback RPCs; it translates between RPC/XDR frames and the internal callback handler interface.
- Risks: `decode_devicenotify_args()` appears to test `dev->cbd_layout_type == NOTIFY_DEVICEID4_CHANGE` when deciding whether to decode `cbd_immediate`, which does not match the earlier `cbd_notify_type` checks and is likely a logic bug; several decode paths allocate arrays from counts supplied on the wire, so malformed peers mainly rely on size/bounds checks in this file.
- Study notes: v4.1+ op ordering is enforced in `preprocess_nfs41_op()` (`CB_SEQUENCE` must be first); duplicate reply cache support is intentionally absent, and `NFS4ERR_RETRY_UNCACHED_REP` is converted into a deferred per-op failure via `cps->drc_status`.
