# Research: sources/bpf-next/fs/nfsd/nfs3xdr.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/nfs3xdr.c`
- Purpose: provides NFSv3 XDR decode/encode support, including filehandles, attrs, procedure arguments/results, and READDIR/READDIRPLUS entry formatting.
- Important symbols: decoders like `svcxdr_decode_nfs_fh3()`, `svcxdr_decode_sattr3()`, and all `nfs3svc_decode_*`; encoders like `svcxdr_encode_fattr3()`, `svcxdr_encode_post_op_attr()`, `svcxdr_encode_wcc_data()`, and all `nfs3svc_encode_*`; directory entry encoders `nfs3svc_encode_entry3()` / `entryplus3()`.
- Dependencies/configuration: relies on XDR stream primitives, `fh_getattr`, `lease_get_mtime`, namespace-aware UID/GID conversion, and export metadata (`fh_export->ex_fsid`, `ex_uuid`) when deriving the NFSv3 `fsid`.
- Integration role: protocol-marshalling layer beneath `nfs3proc.c`. It is responsible for exact NFSv3 wire layout and response page accounting.
- Risks: this is length- and buffer-sensitive code. READ/READLINK/READDIR encode directly into page-backed response buffers; failure paths must roll back `dirlist.len` and cookie state correctly. `compose_entry_fh()` for READDIRPLUS walks dentries and refuses mountpoints, which affects visibility of entries with handles/attrs.
- Study notes: `svcxdr_encode_post_op_attr()` and `svcxdr_encode_wcc_data()` are core primitives reused across many procedures. Also note how `fsid_source(fhp)` decides whether NFSv3 reports numeric fsid, UUID-derived fsid, or device number.
