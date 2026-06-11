# Research: sources/bpf-next/include/linux/ipv6_route.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipv6_route.h`
Purpose: tiny routing helper header for IPv6 route preference encoding. Key symbols: `IPV6_EXTRACT_PREF()` and `IPV6_DECODE_PREF()`, both operating on `RTF_PREF_MASK` bits from the UAPI route flags. Dependencies: only the UAPI IPv6 route header. Risks/study notes: this is purely bit manipulation; correctness depends on callers using the same encoded preference convention.
