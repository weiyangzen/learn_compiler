# Research: sources/bpf-next/include/uapi/linux/batadv_packet.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/batadv_packet.h`
Purpose: Wire-format definition header for batman-adv packets: routing OGMs, ELP, ICMP/TP meter, unicast/broadcast/multicast/fragment/coded packets, TVLV containers, and related enums/flags.

Important symbols/configuration: Packet type enums (`batadv_packettype`, `batadv_subtype`, `batadv_icmp_packettype`, `batadv_tvlv_type`), compatibility constant `BATADV_COMPAT_VERSION`, packed wire structs such as `batadv_ogm_packet`, `batadv_ogm2_packet`, `batadv_frag_packet`, `batadv_unicast_tvlv_packet`, and flexible-array TVLV payloads like `batadv_tvlv_tt_data`. `BATADV_OGM_HLEN`, `BATADV_ELP_HLEN`, `BATADV_ICMP_MAX_PACKET_SIZE` expose layout-derived sizes.

Dependencies/integration: Includes byteorder, Ethernet, and fixed-width type headers. This is shared between kernel and user space tooling like `batctl`, and it defines on-the-wire binary layouts, not just control-plane metadata.

Risks: ABI sensitivity is high because of `#pragma pack(2)`, explicit alignment comments, bitfields in `batadv_frag_packet` gated by endianness macros, mixed host/network byte order (`timestamp` intentionally host-endian), and flexible arrays annotated with `__counted_by_be(num_vlan)`. Any consumer must honor endianness and exact struct sizes.

Study notes: Separate “general header” fields repeated across packet families from payload-specific content. The comments explain why 2-byte packing is required to preserve Ethernet payload alignment; that rationale is central when auditing compatibility.
