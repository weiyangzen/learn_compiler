# Research: sources/bpf-next/include/linux/dccp.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/dccp.h`
- Purpose: small helper header for parsing DCCP headers beyond the UAPI layout.
- Important symbols/config: `dccp_hdrx()`, `__dccp_basic_hdr_len()`, `dccp_hdr_seq()`, `__dccp_hdr_len()`.
- Dependencies/integration: sits on top of `uapi/linux/dccp.h` and uses network byte-order helpers and packet-type-dependent header sizing.
- Risks/study notes: assumes the buffer contains enough bytes for optional extended headers. Sequence number assembly depends on `dccph_x`; mixed 48-bit/24-bit handling is encoded directly here, so protocol parsers must use these helpers rather than reimplement.
