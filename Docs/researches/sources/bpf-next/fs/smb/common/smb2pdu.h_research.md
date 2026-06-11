# Research: sources/bpf-next/fs/smb/common/smb2pdu.h

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/common/smb2pdu.h`
- Purpose: central SMB2/SMB3 protocol definition header containing command IDs, wire structs, constants, flags, negotiate contexts, create contexts, IOCTL payloads, read/write/query/set/notify/lock structs, lease/oplock structs, and access-right masks.
- Important symbols/configuration: host-endian vs little-endian command constants (`SMB2_*_HE` and `SMB2_*`); base headers (`smb2_hdr`, `smb3_hdr_req`, `smb2_transform_hdr`, compression headers); negotiate context structs for preauth, encryption, compression, transport, RDMA, signing, POSIX; request/response structs for tree connect, session setup, create, close, read, write, flush, lock, echo, query directory, ioctl, query/set info, notify; create context payloads for durable handles, leases, app instance IDs; large access/share/create flag sets.
- Dependencies: `linux/types.h`, `linux/build_bug.h`, and helper macros such as `DECLARE_FLEX_ARRAY`, `static_assert`, `offsetof`, `struct_group_attr`, `__struct_group`.
- Integration role: this is the primary SMB2/3 wire ABI contract for the client stack. Most client code will include it directly or indirectly to build PDUs, parse responses, and reason about capabilities and negotiated dialect features.
- Risks: the file is dense and protocol-sensitive. Padding/alignment is a recurring concern, and comments explicitly note that some servers require 8-byte padding for negotiate/create contexts. Many fields are opaque handles or endian-encoded values, so treating them as normal CPU-endian scalars is a common bug class.
- Study notes: the header is organized by protocol area and mirrors spec terminology closely, even when that diverges from normal kernel naming style. A useful reading strategy is to start with `smb2_hdr`, then negotiation, then the individual command families actually used by the transport and higher-level file-operation paths.
