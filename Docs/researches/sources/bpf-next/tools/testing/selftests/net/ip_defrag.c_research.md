# Research: sources/bpf-next/tools/testing/selftests/net/ip_defrag.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip_defrag.c`
- Purpose: raw-fragment generator and UDP receiver validator for IPv4/IPv6 reassembly, including overlap and duplicate-fragment cases.
- Important symbols/configuration:
  - CLI flags control IPv4/IPv6 selection, overlap mode, permissive mode, verbosity.
  - Core state: `udp_payload`, `ip_frame`, `payload_len`, `max_frag_len`, counters, and random `seed`.
  - Checksums: `raw_checksum()`, `udp_checksum()`, `udp6_checksum()`.
  - Fragment emission: `send_fragment()` and `send_udp_frags()`, including odd/even reordering, duplicate fragments, “runs”, and deliberate overlap injection.
  - `recv_validate_udp()` enforces either successful reassembly or expected timeout in overlap cases.
- Dependencies/integration:
  - Used by `ip_defrag.sh` inside a prepared namespace with defrag-related sysctls.
  - Uses raw IP sockets for transmit and UDP sockets for receive on loopback-derived addresses.
- Risks/notes:
  - Overlap logic is intentionally probabilistic; failures may need the printed seed for reproduction.
  - IPv4 raw sends tolerate `EPERM` as non-fatal in some paths, implying environmental variance.
  - Study `cfg_permissive`: it exists specifically for nf_conntrack overlap behavior where some invalid packets may be dropped before reassembly.
