# Research: sources/bpf-next/net/devlink/netlink.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/netlink.c`
- Purpose: generic-netlink transport layer for devlink: family registration, pre/post-doit object lookup/locking, dump iteration, notification multicasts, and per-socket notification filtering.
- Important symbols:
  - Family definition: `devlink_nl_family`, multicast groups, socket-private filter storage.
  - Notify filter: `devlink_nl_notify_filter_set_doit()`, `devlink_obj_desc_match()`, `devlink_nl_notify_filter()`.
  - Object lookup/locking: `devlink_get_from_attrs_lock()`, `devlink_nl_pre_doit*()`, `devlink_nl_post_doit*()`.
  - Dump core: `devlink_nl_dumpit()`, single-instance vs iterator dump helpers.
  - Nested handles: `devlink_nl_put_nested_handle()`.
- Dependencies: generic netlink core, `devlinks` registry from `core.c`, port lookup helpers, namespace ID translation via `peernet2id_alloc()`.
- Integration role: this file is the common front door for most devlink commands implemented in sibling files.
- Risks/study notes:
  - Handle resolution supports either `INDEX` or `BUS_NAME`+`DEV_NAME`; the synthetic `DEVLINK_INDEX_BUS_NAME` path maps `DEV_NAME` back to numeric index.
  - Notification filtering is per-socket and RCU-protected; emitted objects carry a compact `devlink_obj_desc` so listeners can subscribe narrowly.
  - Visible message-building bug risk: in `devlink_nl_put_nested_handle()`, failure of `nla_put_s32(... DEVLINK_ATTR_NETNS_ID ...)` returns directly without canceling the open nested attribute.
  - The pre/post-doit helpers centralize locking/refcount discipline; most command files rely on `info->user_ptr[0/1]` being set up here.
