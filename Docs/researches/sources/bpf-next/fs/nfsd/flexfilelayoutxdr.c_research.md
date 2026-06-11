# Research: sources/bpf-next/fs/nfsd/flexfilelayoutxdr.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/flexfilelayoutxdr.c`
- Purpose: encodes flex-files `LAYOUTGET` and `GETDEVICEINFO` responses into XDR.
- Important symbols: `nfsd4_ff_encode_layoutget()` serializes `pnfs_ff_layout`; `nfsd4_ff_encode_getdeviceinfo()` serializes `pnfs_ff_device_addr`. Local `struct ff_idmap` holds decimal UID/GID strings for wire encoding.
- Dependencies/configuration: depends on generic XDR stream helpers, `svcxdr_encode_deviceid4`, and kernel uid/gid conversion helpers. It uses exact protocol field ordering and length precomputation.
- Integration role: wire-format backend for `ff_layout_ops`; `flexfilelayout.c` populates the structs, this file turns them into NFSv4.1 flex-files payloads.
- Risks: the encoding path is length-sensitive and fails with `nfserr_toosmall` or `nfserr_resource` if reservation fails. UID/GID are stringified, unlike generic NFSv4 owner encoding, so interoperability assumptions are narrower and intentional.
- Study notes: verify the precomputed `len`, `mirror_len`, `ds_len`, and opaque lengths against RFC layout definitions if debugging client decode issues.
