# Research: sources/bpf-next/net/ipv6/exthdrs_core.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/exthdrs_core.c`
- Purpose: low-level reusable IPv6 extension-header parsing helpers, kept separate so static or partial IPv6 builds can still use them.
- Important symbols: `ipv6_ext_hdr()` classifies well-known extension headers; `ipv6_skip_exthdr()` walks headers to the next transport/unparsable header; `ipv6_find_tlv()` finds a TLV inside an option header; `ipv6_find_hdr()` is the more featureful search routine used by callers needing fragment/auth/routing semantics.
- Dependencies: only core IPv6 header definitions and skb header accessors; exported broadly with `EXPORT_SYMBOL*`.
- Integration role: utility layer used by ICMP, routing, encapsulation, and option-processing code whenever they need to inspect header chains without fully consuming them.
- Risks: comments explicitly acknowledge RFC-ordering violations for pragmatic parsing; behavior around fragments and AH is special-cased and easy to misread if a caller expects full semantic processing instead of structural skipping.
- Study notes: `ipv6_skip_exthdr()` is the minimal helper; `ipv6_find_hdr()` adds policy flags and fragment semantics. Distinguish them before following callers.
