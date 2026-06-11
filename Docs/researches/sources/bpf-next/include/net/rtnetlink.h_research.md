# Research: sources/bpf-next/include/net/rtnetlink.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/rtnetlink.h`
- Purpose: public kernel networking header for rtnetlink message registration and link/address-family extension points; defines the handler ABI used by netlink control paths.
- Important symbols: `rtnl_doit_func`/`rtnl_dumpit_func`, `struct rtnl_msg_handler`, `enum rtnl_link_flags`, `enum rtnl_kinds`, `struct rtnl_newlink_params`, `struct rtnl_link_ops`, `struct rtnl_af_ops`, and helpers like `rtnl_msgtype_kind()`, `rtnl_msg_family()`, `rtnl_newlink_link_net()`.
- Dependencies/integration: builds on `linux/rtnetlink.h`, `net/netlink.h`, `linux/srcu.h`; link drivers and address-family modules register via `rtnl_link_register()` / `rtnl_af_register()`, while generic rtnetlink core consumes the callback tables.
- Risks: many callbacks are lock/lifetime sensitive (`RTNL`, `SRCU`, per-net behavior, module ownership); netns selection is subtle (`src_net`, `link_net`, `peer_net`) and compatibility comments show callers may legally diverge.
- Study notes: read this as the contract layer above netdevice-specific implementations; the `*_size`/`fill_*` pairs describe dump ABI surface, and `MODULE_ALIAS_RTNL_LINK(kind)` shows how link kinds map to loadable modules.
