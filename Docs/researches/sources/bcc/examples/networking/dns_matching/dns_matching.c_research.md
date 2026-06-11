# Research: sources/bcc/examples/networking/dns_matching/dns_matching.c

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/dns_matching/dns_matching.c`
- Purpose: socket filter that passes only DNS request packets whose queried name matches a BPF hash-map entry.
- Key symbols/config: `cache` map keyed by a 255-byte raw DNS-name encoding; parser walks Ethernet/IP/UDP/DNS headers, rejects responses, copies QNAME bytes into `Key`, and returns `-1` only on match.
- Integration/risk/study notes: parser ignores IP header options despite computing `hlen_bytes` and does not handle DNS compression; returning `0` drops all non-matching traffic by design.
