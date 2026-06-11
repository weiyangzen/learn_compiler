# Research: sources/bpf-next/net/ipv6/esp6.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/esp6.c`
- Purpose: IPv6 IPsec ESP transform implementation for XFRM, including encryption/decryption, optional UDP/TCP encapsulation, ESN handling, and state initialization.
- Important symbols: temp-workspace helpers (`esp_alloc_tmp()`, `esp_tmp_*()`), ESN header shims (`esp_output_set_esn()`, `esp_input_set_header()`), outbound split path (`esp6_output_head()`, `esp6_output_tail()`), inbound path (`esp6_input()`, `esp6_input_done2()`), and crypto init (`esp_init_aead()`, `esp_init_authenc()`, `esp6_init_state()`).
- Dependencies: AEAD/authenc crypto APIs, XFRM state/offload helpers, skb SG conversion, NAT-T UDP encapsulation, optional `CONFIG_INET6_ESPINTCP`, IPv6 PMTU/redirect ICMP handling.
- Integration role: registered as IPv6 `xfrm_type`/`xfrm6_protocol` for `IPPROTO_ESP`; performs packet transformation around the generic XFRM pipeline and supports encapsulated ESP transport modes.
- Risks: ESN handling temporarily rewrites ESP headers and must restore them on both sync and async paths; scatterlist source/destination divergence requires manual frag-page unref; transport/tunnel/BEET header accounting depends on crypto IV/auth sizes and encapsulation type.
- Study notes: the cleanest reading order is `esp6_output()` -> `esp6_output_head()` -> `esp6_output_tail()` -> completion callbacks, then mirror that with `esp6_input()` -> `esp6_input_done2()`.
