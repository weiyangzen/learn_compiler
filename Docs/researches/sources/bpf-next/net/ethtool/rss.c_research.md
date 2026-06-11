# Research: sources/bpf-next/net/ethtool/rss.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/rss.c`
- Purpose: full ethtool netlink implementation for RSS query/set/create/delete, including global RSS config, per-context RSS config, indirection tables, hash keys/functions, input transforms, and per-flow hash-field settings.
- Important symbols: `struct rss_req_info`, `struct rss_reply_data`, `rss_prepare_*()`, `ethnl_rss_set_validate()`, `ethnl_rss_set()`, `ethnl_rss_create_doit()`, `ethnl_rss_delete_doit()`, `ethtool_rss_notify()`. `ethtool_rxfh_ft_nl2ioctl[]` maps netlink flow attrs to ioctl-era flow IDs.
- Dependencies/integration: heavily coupled to `ethtool_ops` RSS hooks (`get_rxfh`, `set_rxfh`, `create_rxfh_context`, `modify_rxfh_context`, `remove_rxfh_context`, `get/set_rxfh_fields`), `dev->ethtool->rss_lock`, and the `rss_ctx` xarray.
- Risks/study notes: memory management is nontrivial because indirection table and key buffers are dynamically allocated in multiple paths and must be freed on every exit path. Per-context support is feature-gated separately for keys and flow fields. Symmetric input transform requires compatible existing or requested hash-field layouts. Context create path allocates an ID in xarray before calling the driver and rolls it back on failure.
