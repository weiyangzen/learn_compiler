# Research: sources/bpf-next/include/net/lwtunnel.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/lwtunnel.h`
- Purpose: core lightweight tunnel encapsulation interface for routing, including state objects, encapsulation ops registration, redirect flags, and build/fill/xmit hooks with `CONFIG_LWTUNNEL` stubs.
- Important symbols: `struct lwtunnel_state`, `struct lwtunnel_encap_ops`, redirect flags `LWTUNNEL_STATE_{OUTPUT,INPUT,XMIT}_REDIRECT`, `LWTUNNEL_XMIT_{DONE,CONTINUE}`, refcount helpers `lwtstate_get/put`, `lwtunnel_set_redirect()`, and registration/build helpers.
- Configuration: behavior bifurcates hard on `CONFIG_LWTUNNEL`; disabled builds get no-op or `-EOPNOTSUPP` stubs, with extack messaging for invalid encap-type requests.
- Dependencies: rtnetlink/netdevice/skbuff routing core, netlink attrs, RCU, modules, and dst entry hooks.
- Integration role: tunnel providers implement `lwtunnel_encap_ops`; route/nexthop code can attach `lwtunnel_state` to dst entries and optionally redirect output/input/xmit through wrapper functions.
- Risks: redirect setup overwrites `dst->output`/`dst->input` after saving originals, so ordering/lifetime must be exact; headroom logic only applies for redirect cases and only when `headroom < mtu`, which is easy to misread; disabled-config stubs can hide missing feature wiring until runtime.
- Study notes: read this as an interface contract between routing core and encapsulation modules. The split between `build_state`, `fill_encap`, `cmp_encap`, and redirect/xmit hooks shows the intended lifecycle: parse netlink config, allocate state, attach to route, and intercept packet path if flagged.
