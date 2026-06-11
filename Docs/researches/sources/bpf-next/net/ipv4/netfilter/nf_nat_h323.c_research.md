# Research: sources/bpf-next/net/ipv4/netfilter/nf_nat_h323.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_nat_h323.c`
- Purpose: NAT helper for H.323 control/data channels, rewriting embedded addresses/ports in H.225/H.245 payloads and installing related expectations.
- Important symbols: low-level `set_addr()` rewrites embedded transport addresses inside TCP/UDP payloads using NAT mangle helpers; protocol-specific wrappers (`set_h225_addr`, `set_h245_addr`) feed it structure offsets; `nat_rtp_rtcp()`, `nat_t120()`, `nat_h245()`, `nat_q931()`, and `nat_callforwarding()` allocate/refresh expectations and rewrite payloads; `ip_nat_q931_expect()` / `ip_nat_callforwarding_expect()` customize follow-on NAT setup; module init installs `nfct_h323_nat_hook` and registers helper expectfns.
- Dependencies: conntrack expectations/helpers, NAT payload manglers, H.323 parser structs/functions from `nf_conntrack_h323.h`, TCP/UDP header access, RCU hook publication.
- Integration role: optional application-layer NAT helper that allows legacy H.323 signaling to survive address/port translation by synchronizing control-channel payload rewrites with related-flow expectations.
- Risks: complex, stateful, protocol-parser-heavy code. Many failure paths log and return partial success/failure; expectation exhaustion or port-allocation failure degrades functionality. Payload rewrite correctness depends on parser offsets and skb linearization after mangle helpers.
- Study notes: this is application-protocol NAT glue, not generic NAT logic. Follow one helper path, such as Q.931 or RTP/RTCP, end-to-end to understand the pattern.
