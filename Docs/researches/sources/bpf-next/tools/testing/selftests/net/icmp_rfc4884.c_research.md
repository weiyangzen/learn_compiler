# Research: sources/bpf-next/tools/testing/selftests/net/icmp_rfc4884.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/icmp_rfc4884.c`
- Purpose: kselftest harness case for RFC 4884 ICMP/ICMPv6 extended error parsing on the socket error queue, especially `ee_rfc4884.len` offset reporting and `SO_EE_RFC4884_FLAG_INVALID`.
- Important symbols:
  - `ip_case_info` abstracts IPv4 vs IPv6 socket domain, sockopts (`IP_RECVERR[_RFC4884]`, `IPV6_RECVERR[_RFC4884]`), raw protocol, packet builder, and minimum payload threshold.
  - Packet builders: `build_orig_dgram_v4/v6()`, `build_rfc4884_ext()`, `build_icmpv4_pkt()`, `build_icmpv6_pkt()`.
  - Validation path: `check_rfc4884_offset()` reads `MSG_ERRQUEUE`, filters matching control messages, checks offset and invalidity flag.
- Configuration/test matrix: many `FIXTURE_VARIANT_ADD` cases cover IPv4/IPv6, extension present/absent, payload below/at/above 128-byte original datagram threshold, bad extension checksum, and bad object lengths.
- Dependencies/integration:
  - Uses `../kselftest_harness.h`.
  - Relies on raw sockets plus a private network namespace (`unshare(CLONE_NEWNET)`) with loopback brought up via `bringup_loopback()`.
  - Sends crafted ICMP/ICMPv6 errors into loopback and inspects kernel error queue behavior on a bound UDP socket.
- Risks/notes:
  - Checksum code is simplified and intentionally local to the crafted packets; behavior depends on kernel raw-socket acceptance of these frames.
  - `build_orig_dgram_v4()` computes IPv4 header checksum without explicitly zeroing fields first, but caller `build_icmpv4_pkt()` clears the whole packet buffer before construction.
  - Study the semantic difference in offset units: RFC4884 offset becomes payload length only when extension exists and original datagram length reaches the minimum threshold.
