# Research: sources/bpf-next/fs/nfs/nfs2xdr.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs2xdr.c`
Implements NFSv2 XDR encode/decode logic and publishes the `nfs_version2` RPC procedure table. Important areas: basic type encoders/decoders (`decode_stat`, `decode_fattr`, time and path helpers), request marshalling for classic NFSv2 procedures, read/write page handling, directory entry decoding (`nfs2_decode_dirent()`), and `nfs_procedures[]`. Dependencies are SUNRPC XDR streams, NFSv2 wire constants, user namespace ID mapping, page-backed RPC buffers, and trace hooks. Integration role: the wire-format backend for all NFSv2 client RPCs. Risks/study notes: v2 uses 32-bit sizes/offsets heavily; some behavior preserves historical interoperability quirks like `useconds=1000000` for “set to server time” and FIFO special-casing via `NFS2_FIFO_DEV`; several decode paths defend against oversized names/paths and “server cheating” when opaque lengths exceed bytes received.
