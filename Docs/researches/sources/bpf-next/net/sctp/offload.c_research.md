# Research: sources/bpf-next/net/sctp/offload.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/offload.c`
Purpose: SCTP GRO/GSO offload registration and segmentation logic for IPv4/IPv6.

- `sctp_gso_segment()` validates SCTP GSO skbs, strips the SCTP common header for segmentation, fast-paths trusted GSO layouts via `skb_gso_ok()`, otherwise calls `skb_segment()`, then recomputes SCTP CRCs in software when hardware `NETIF_F_SCTP_CRC` is unavailable.
- `sctp_gso_make_checksum()` forces checksum metadata into a state suitable for SCTP CRC generation and UDP-tunnel checksum compatibility.
- `sctp_offload` and `sctp6_offload` register identical `.gso_segment` callbacks for `IPPROTO_SCTP`.
- `sctp_offload_init()` installs IPv4 and IPv6 offload handlers, with rollback if the IPv6 registration fails.
- Dependencies: generic net offload APIs, skb GSO metadata, SCTP checksum helpers.
- Integration role: supports large outbound SCTP packets assembled in `output.c` and emitted by AF-specific xmit paths.
- Risks: segmentation logic depends on precise skb layout assumptions; packets from untrusted sources can reach the `skb_gso_ok()` path, so the code explicitly resets `gso_segs`.
- Study notes: this file pairs with `output.c`’s GSO packet assembly; one builds large logical SCTP packets, this file splits them for devices/stacks that need segmentation.
