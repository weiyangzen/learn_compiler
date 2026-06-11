# Research: sources/bpf-next/net/ife/ife.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ife/ife.c`
- Purpose: provides encoding/decoding helpers for IFE metadata headers and TLV metadata records around packet payloads.
- Important symbols: `struct ifeheadr` stores `metalen`; `ife_encode()` prepends outer Ethernet header copy plus IFE metadata header; `ife_decode()` validates/pulls the metadata wrapper and returns TLV area; `ife_tlv_meta_encode()`, `ife_tlv_meta_decode()`, and `ife_tlv_meta_next()` manipulate metadata TLVs; `__ife_tlv_meta_valid()` enforces length/alignment bounds.
- Dependencies: skb headroom manipulation (`skb_cow_head`, `__skb_push`, `__skb_pull`), device hard-header length, netlink attribute alignment helpers like `NLA_HDRLEN`/`nla_total_size`.
- Integration role: this is a utility library exported with `EXPORT_SYMBOL_GPL`, intended for other traffic-control or encapsulation code to build/parse IFE packets.
- Binary/protocol details: metadata length includes `IFE_METAHDRLEN`; TLV header is packed as `type` + `len` in network order; payload data starts after a 4-byte TLV header.
- Risks: the implementation assumes `skb->dev` and `hard_header_len` are meaningful; `ife_decode()` trusts `metalen` after bounded pulls but callers still need to respect returned limits; `ife_tlv_meta_encode()` expects caller-provided network-order semantics for payload contents.
- Study notes: read `ife_encode()` and `ife_decode()` together to understand the wire layout, then use the TLV helpers to see how metadata is iterated safely.
