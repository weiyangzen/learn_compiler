# Research: sources/bpf-next/net/ipv6/ipcomp6.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ipcomp6.c`
- Purpose: IPv6 IPComp XFRM support per RFC 3173, including state initialization, tunnel-association state creation, protocol registration, and ICMPv6 error handling for compressed traffic.
- Important symbols:
  - `ipcomp6_init_state` validates mode, sets header overhead, invokes generic `ipcomp_init_state`, and for tunnel mode attaches an auxiliary IPv6 tunnel state.
  - `ipcomp6_tunnel_create` / `ipcomp6_tunnel_attach` allocate or look up the associated IPv6 tunnel XFRM state and maintain `tunnel_users`.
  - `ipcomp6_err` maps ICMPv6 PTB/redirect back to the correct XFRM state using the CPI-derived SPI.
  - Registered objects are `ipcomp6_type` and `ipcomp6_protocol`.
- Dependencies/integration:
  - Thin wrapper over generic XFRM/IPComp code (`ipcomp_input`, `ipcomp_output`, `ipcomp_destroy`, `ipcomp_init_state`) plus IPv6 tunnel SPI allocation and PMTU/redirect helpers.
- Risks:
  - Tunnel attachment is stateful and reference-counted; failure paths explicitly mark state dead and release it.
  - Only transport and tunnel modes are accepted; unsupported mode handling is intentional and enforced with extack text.
- Study notes: most logic is control-plane/XFRM registration glue. The actual compression/decompression work is delegated to generic IPComp helpers, not implemented here.
