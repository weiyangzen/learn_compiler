# Research: sources/bpf-next/include/linux/netlink.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netlink.h`
- Purpose: core kernel netlink API, skb control block metadata, extack reporting, dump helpers, capability checks, and socket creation/send paths.
- Key symbols: `netlink_skb_parms`, `NETLINK_CB`, `netlink_kernel_cfg`, `netlink_ext_ack` plus `NL_SET_ERR_*` macros, broadcast/unicast APIs, `netlink_callback`, `netlink_dump_control`, tap registration.
- Dependencies/integration: foundational header used by nfnetlink and many other kernel netlink families.
- Risks/study notes: extack macros intentionally preserve static strings and small formatted buffers; `netlink_skb_clone()` carries destructor for vmalloc-backed heads; dump context now prefers `ctx` over deprecated `args`.
