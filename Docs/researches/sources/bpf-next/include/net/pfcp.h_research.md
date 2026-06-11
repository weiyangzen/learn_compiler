# Research: sources/bpf-next/include/net/pfcp.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/pfcp.h`
- Purpose: small protocol/header definition for PFCP tunneling/control support plus device-kind detection.
- Important symbols: `PFCP_PORT`, `struct pfcphdr`, node/session header variants, `struct pfcp_metadata`, headroom constants, helpers `pfcp_hdr*()`, and `netif_is_pfcp()`.
- Dependencies: UAPI Ethernet/IP/UDP/IPv6 headers, tunnel metadata, netdevice.
- Integration role: supports parsing PFCP packets on UDP/8805 and tagging metadata such as `seid` and node/session type.
- Risks/study notes: session header uses endian-dependent bitfields for message priority; `PFCP_VERSION_MASK` covers low 5 bits of `flags`, so users must know full flag layout externally.
