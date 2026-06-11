# Research: sources/bpf-next/net/ethtool/netlink.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/netlink.c`
- Purpose: core generic-netlink infrastructure for ethtool. It registers the family, parses common headers, dispatches GET/SET/ACT commands, runs per-device/per-PHY dump flows, and sends multicast notifications.
- Important symbols: `ethtool_genl_family`, header policies, `ethnl_parse_header_dev_get()`, `ethnl_ops_begin()/complete()`, unified handlers `ethnl_default_doit()`, `_dumpit()`, `_start()`, `_done()`, `_set_doit()`, per-PHY dump variants, notification path `ethnl_notify()` / `ethtool_notify()`, and operation tables `ethnl_default_requests[]`, `ethtool_genl_ops[]`, `ethnl_default_notify_ops[]`.
- Dependencies: `netlink.h`, `module_fw.h`, many per-command request-op instances, PM runtime, RTNL/netdev ops locking, `genetlink`, socket private storage, netdevice notifier chain.
- Integration role: this is the modern ethtool control-plane backbone. Individual files like `linkmodes.c` plug into it through `struct ethnl_request_ops`, while legacy ioctl code can still reuse its notification path.
- Risks: generic infrastructure means small mistakes propagate widely. Key sensitive areas are lock/refcount lifetimes across parse, dump iteration, and notifications; `cfg_pending` swap in `ethnl_default_set_doit()`; and asymmetry between GET and notification paths. The notifier blocks interface-up during module flashing.
- Study notes: understand the architecture here before reading individual command handlers. The repeated request-op pattern is the organizing principle for the whole `net/ethtool` netlink subtree.
