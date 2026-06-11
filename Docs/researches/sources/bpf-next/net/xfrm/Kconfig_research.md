# Research: sources/bpf-next/net/xfrm/Kconfig

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/Kconfig`
- Purpose: declares build-time feature switches for the XFRM/IPsec subsystem and optional user ABI, interface, algorithm, PF_KEY, IPComp, IPTFS, and ESP-in-TCP support.
- Important configuration: `XFRM` is the core bool gated by `INET`; `XFRM_ALGO` pulls crypto primitives; `XFRM_USER` exposes netlink config; `XFRM_USER_COMPAT` adds compat netlink ABI; `XFRM_INTERFACE`, `XFRM_MIGRATE`, `XFRM_STATISTICS`, `XFRM_IPTFS`, and `XFRM_ESPINTCP` gate major implementation files.
- Dependency shape: many options `select` crypto backends and `XFRM`; `XFRM_INTERFACE` also requires `IPV6`; `XFRM_USER_COMPAT` depends on compat alignment/unaligned-access support.
- Integration role: this file controls which net/xfrm objects are compiled and which user/kernel ABIs exist at runtime.
- Risks/study notes: Kconfig help text documents deprecated PF_KEY and partial/experimental-feeling features like IPTFS; when tracing behavior, first confirm which symbols are enabled because many codepaths are fully compiled out.
