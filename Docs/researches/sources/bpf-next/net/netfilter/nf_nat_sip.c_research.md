# Research: sources/bpf-next/net/netfilter/nf_nat_sip.c

Source group: `group-004111-753dc8b0a530`
Grouped report: `Docs/researches/groups/group-004111-753dc8b0a530_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_sip.c`
Purpose: NAT helper for SIP signaling and SDP payload rewriting. It rewrites SIP URIs/headers and SDP address/port fields so conntrack/NAT expectations stay aligned with translated endpoints, for both IPv4 and IPv6.

Important symbols/configuration:
- `nat_helper_sip`, `sip_nat`, `sip_hooks`: registration objects that bind SIP NAT helper behavior into conntrack/NAT hook infrastructure.
- `mangle_packet()`: central TCP/UDP payload rewrite wrapper; recalculates offsets relative to L4 header and refreshes `*dptr`/`*datalen` after modification.
- `sip_sprintf_addr()` / `sip_sprintf_addr_port()`: protocol-aware string formatting, including IPv6 bracket handling.
- `nf_nat_sip()`: main SIP message mangler; handles request URI, topmost `Via`, `maddr=`, `received=`, `rport=`, `Contact`, `From`, `To`, and Cisco `forced_dport` reply-port fixup.
- `nf_nat_sip_expect()` / `nf_nat_sip_expected()`: mutate expectations for related SIP signaling/media flows and apply NAT setup on realized child connections.
- SDP helpers: `mangle_content_len()`, `mangle_sdp_packet()`, `nf_nat_sdp_addr()`, `nf_nat_sdp_port()`, `nf_nat_sdp_session()`, `nf_nat_sdp_media()`.

Dependencies:
- Conntrack/NAT core: `nf_ct_get`, `nf_nat_setup_info`, `nf_nat_exp_find_port`, `nf_ct_expect_related`, `nf_ct_unexpect_related`, `nf_ct_seqadj_set`.
- SIP parser helpers from `nf_conntrack_sip`: `ct_sip_parse_*`, `ct_sip_get_*`.
- Transport-specific manglers: `__nf_nat_mangle_tcp_packet`, `nf_nat_mangle_udp_packet`.

Integration role:
- Exposes a `struct nf_nat_sip_hooks` table through global RCU pointer `nf_nat_sip_hooks`; conntrack SIP code can call back into these NAT transformations.
- Registers/unregisters both NAT helper and expectation callback during module init/exit.

Risks:
- Offset-sensitive logic is fragile; every payload rewrite must refresh pointers and adjust content length, especially for TCP sequence tracking.
- SIP/SDP parsing is best-effort and selective; malformed but partially parseable payloads may skip rewriting or cause drop on failed mangle.
- Expectation pairing in `nf_nat_sip_expected()` depends on matching saved tuples under `nf_conntrack_expect_lock`; subtle tuple mismatches can affect SRC NAT setup.

Study notes:
- Track the dataflow `parse -> map_addr/mangle_packet -> seq/content-length adjustment`.
- `forced_dport` is a special-case compatibility knob carried in `nf_ct_sip_master`.
- Media expectation handling tries to preserve RTP/RTCP adjacent ports, falling back across even ports until a free pair is found.
