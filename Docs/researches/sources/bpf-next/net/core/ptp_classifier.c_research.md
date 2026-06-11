# Research: sources/bpf-next/net/core/ptp_classifier.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/ptp_classifier.c`
- Purpose: packet classifier for PTP traffic using a prebuilt classic-BPF program, plus helpers to parse PTP headers from classified packets.
- Important symbols: `ptp_classify_raw()` runs `ptp_insns`; `ptp_parse_header()` computes the PTP header pointer based on `PTP_CLASS_*` bits and validates packet bounds; `ptp_msg_is_sync()` checks for `PTP_MSGTYPE_SYNC`; `ptp_classifier_init()` builds the BPF program from the embedded `sock_filter` array.
- Dependencies/config: `bpf_prog_create/run`, `struct sk_buff`, VLAN/IP/UDP/PTP header layout constants.
- Integration role: fast classifier for hardware timestamping/PTP consumers that need to recognize event messages across Ethernet, VLAN, IPv4, and IPv6 encapsulations.
- Risks: offset math assumes fixed IPv6 header length and no IPv6 extension headers; raw pointer bounds check is only against linear data extent visible in `skb->data + skb->len`.
- Study notes: the comment block is effectively the source of truth for the BPF program logic and easier to audit than the instruction array.
