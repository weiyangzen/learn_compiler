# Research: sources/bpf-next/include/uapi/linux/if_packet.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_packet.h`
- Purpose: AF_PACKET socket ABI, including legacy sockaddr forms and PACKET_MMAP ring formats.
- Important symbols: `sockaddr_pkt`, `sockaddr_ll`; `PACKET_*` socket options and fanout modes; `tpacket_*` stats/headers/request structs; status bits `TP_STATUS_*`; version enum `TPACKET_V1..V3`; multicast membership `packet_mreq`; `fanout_args`.
- Dependencies/integration: uses `asm/byteorder.h`, `linux/types.h`; consumed by packet sniffers, tracers, traffic generators, and zero-copy capture code.
- Risks: layout/alignment are critical (`TPACKET_ALIGNMENT`, `TPACKET*_HDRLEN`); endianness-dependent bitfields in `fanout_args`; versioned ring headers are not interchangeable. Userspace must negotiate `PACKET_VERSION` and map structures accordingly.
- Study notes: V1/V2 are per-frame, V3 adds block descriptors and batching; status bits encode both ownership and optional metadata validity.
