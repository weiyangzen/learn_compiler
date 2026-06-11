# Research: sources/bpf-next/net/ipv4/ip_options.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/ip_options.c`
- Purpose: IPv4 option construction, compilation/validation, echoing for replies, per-fragment sanitization, forwarding updates, and source-route receive handling.
- Important symbols: `ip_options_build()` writes compiled options into an outgoing header and fills RR/TS/source-route fields; `__ip_options_compile()` parses and validates raw option bytes, records offsets in `struct ip_options`, and may update in-skb options when routing context is available.
- Reply/transform helpers: `__ip_options_echo()` builds response options from received options; `ip_options_fragment()` turns non-copied options into NOPs for fragments; `ip_options_undo()` reverses local mutations applied during compile/build.
- Receive/forward path: `ip_forward_options()` updates RR/TS/SRR fields during forwarding and recomputes checksum if changed; `ip_options_rcv_srr()` walks strict/loose source route hops via route lookups and sets `srr_is_hit`/`nexthop`.
- Dependencies and integration: uses routing helpers, ICMP parameter-problem reporting, `fib_compute_spec_dst()`, address-type checks, and optional CIPSO validation; several option types require `CAP_NET_RAW` when originating raw options.
- Risks and study notes: all pointer arithmetic is bounds-sensitive and errors are reported through ICMP with byte offsets; source-route handling mutates headers in place and is gated by device policy in the caller; privileged-option checks make this file partly a policy boundary, not just a parser.
