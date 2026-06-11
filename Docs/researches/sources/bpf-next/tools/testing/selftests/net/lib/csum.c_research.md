# Research: sources/bpf-next/tools/testing/selftests/net/lib/csum.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/csum.c`
Standalone checksum-offload exerciser for NIC Rx/Tx paths across IPv4/IPv6 and UDP/TCP: it crafts packets manually or via UDP sockets, optionally adds a trivial UDP encapsulation header, and validates both protocol-stack and `PF_PACKET` observations including `PACKET_AUXDATA` checksum status. Key configuration lives in global `cfg_*` flags set by `parse_args()`, with core builders/validators in `build_packet*()`, `recv_verify_packet*()`, `do_tx()`, and `do_rx()`. Dependencies are raw/packet sockets, `virtio_net_hdr`/`PACKET_VNET_HDR`, classic socket filter APIs, and kernel checksum semantics such as `CHECKSUM_PARTIAL` and `TP_STATUS_CSUM_VALID`; integration is manual or external rather than via the normal kselftest runner. Risks: root/raw-socket requirements, environment-specific NIC offload behavior, global state coupling (`iph_addr_p`), and timing/GRO interactions that can change observed checksum handling. Study note: the code explicitly distinguishes “packet delivered” from “packet checksum validated,” which is central to understanding Rx expectations.
