# Research: sources/bpf-next/include/uapi/linux/dccp.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dccp.h`
Purpose: protocol header definitions, option numbers, feature IDs, socket options, and helper logic for Datagram Congestion Control Protocol. Important symbols: wire structs `dccp_hdr`, `dccp_hdr_ext`, `dccp_hdr_request`, `dccp_hdr_ack_bits`, `dccp_hdr_response`, `dccp_hdr_reset`; enums for packet types, reset codes, options, CCIDs, features, cmsg types, queue policy; inline helper `dccp_packet_hdr_len()`, and `DCCP_SOCKOPT_*` constants. Dependencies/integration: includes `asm/byteorder.h` for endian-dependent bitfields and is used by packet parsers plus socket-layer userspace. Risks/study notes: bitfield layout depends on endian macros being correct; packet header sizing depends on packet type and extended sequence-number mode, so raw parsers must combine several fields carefully.
