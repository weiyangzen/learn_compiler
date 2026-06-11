# Research: sources/bpf-next/include/linux/ip.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ip.h`
Purpose: small IPv4 helper header wrapping `sk_buff` header access and total-length handling. Important symbols: `ip_hdr()`, `inner_ip_hdr()`, `ipip_hdr()`, `ip_transport_len()`, `iph_totlen()`, `skb_ip_totlen()`, and `iph_set_totlen()`; `iph_totlen()` has a GSO/TCP fallback when `tot_len` is zero. Dependencies: `struct sk_buff`, `struct iphdr`, network byte-order helpers, and UAPI IPv4 definitions. Risks/study notes: callers must understand that zero `tot_len` is treated specially for GSO TCP packets, and `iph_set_totlen()` writes zero when the length exceeds 16-bit IPv4 MTU encoding.
