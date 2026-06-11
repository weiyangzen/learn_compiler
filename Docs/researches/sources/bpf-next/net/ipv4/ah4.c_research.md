# Research: sources/bpf-next/net/ipv4/ah4.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/ah4.c`
- Purpose: IPv4 IPsec AH transform implementation, including outbound/inbound authentication processing, state initialization, ICMP error handling, and xfrm protocol/type registration.
- Important symbols: `ah_output()` and `ah_input()` compute/verify AH ICVs over packet scatterlists; async completions are handled by `ah_output_done()` and `ah_input_done()`; `ah_init_state()` allocates `struct ah_data`, binds the auth algorithm, validates trunc/full ICV lengths, and sets `x->props.header_len`; `ah4_err()` handles PMTU/redirect feedback; `ah_type` and `ah4_protocol` register AH with xfrm.
- Dependencies: xfrm core, IPv4 headers/options handling, crypto ahash API, scatterlists, replay/ESN state in `XFRM_SKB_CB`, ICMP and routing helpers.
- Protocol details: mutable IPv4 fields are zeroed or sanitized with `ip_clear_mutable_options()` before authentication; ESN support appends high sequence number words into the hash input; output sets `ah->hdrlen`, `spi`, and `seq_no`.
- Integration role: this is the actual AH algorithm glue for AF_INET xfrm state and inbound/outbound packet pipelines.
- Risks: many temporary buffers are manually packed into one allocation (`ah_alloc_tmp()`); correctness depends on header mutation/restoration symmetry; async crypto paths must preserve skb state through callbacks; option sanitization is security-critical.
- Study notes: compare `ah_output()` vs `ah_input()` to see exact authenticated bytes and how skb layout is adjusted before and after AH processing.
