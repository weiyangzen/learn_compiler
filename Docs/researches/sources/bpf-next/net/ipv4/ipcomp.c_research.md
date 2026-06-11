# Research: sources/bpf-next/net/ipv4/ipcomp.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ipcomp.c`
- Purpose: IPv4 IPComp integration with XFRM. It registers the IPComp transform type/protocol, handles ICMP feedback for compressed flows, and creates/attaches an associated IPIP tunnel state for tunnel-mode compression.
- Important symbols: `ipcomp4_err()` converts ICMP frag-needed/redirect signals into `ipv4_update_pmtu()` or `ipv4_redirect()` on the matching XFRM state; `ipcomp_tunnel_create()` synthesizes an `IPPROTO_IPIP` tunnel state from an IPComp state; `ipcomp_tunnel_attach()` looks up or inserts that tunnel state and bumps `tunnel_users`; `ipcomp4_init_state()` validates mode, sets `header_len`, initializes compression, and attaches the tunnel when in tunnel mode.
- Dependencies/configuration: entirely dependent on XFRM core (`xfrm_register_type`, `xfrm4_protocol_register`, `xfrm_state_lookup/insert/put`, `xfrm_init_state`) and generic IPComp helpers (`ipcomp_init_state`, `ipcomp_input`, `ipcomp_output`, `ipcomp_destroy`).
- Integration role: it is the IPv4 XFRM binding for RFC3173 compression. It does not implement dataplane compression itself here; instead it wires the generic IPComp transform into IPv4 protocol registration and tunnel bookkeeping.
- Risks: tunnel attachment relies on external locking (`xfrm_cfg_mutex` per comment) and dual references (`state` plus `tunnel_users`); synthetic tunnel-state creation copies a subset of properties, so omissions would be subtle; ICMP mapping only handles a small set of message types.
- Study notes: focus on why tunnel mode needs a paired `IPPROTO_IPIP` state and how `t->id.spi = x->props.saddr.a4` is used; this file is small, so it is a good entry point into XFRM/IPComp interactions before reading the generic IPComp code.
