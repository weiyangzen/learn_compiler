# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.c`
- Purpose: common application-layer dispatch for NFP app types, covering app selection, netdev/repr lookup, lifecycle start/stop, notifier hookup, representor pointer swaps, stats delegation, and control-message skb allocation.
- Important symbols/config: static `apps[]` table maps firmware app IDs to `app_nic`/`app_bpf`/`app_flower`/`app_abm`; `nfp_app_from_netdev()`, `nfp_app_ndo_init()/uninit()`, `nfp_app_start()/stop()`, `nfp_app_alloc()/free()`, and `nfp_app_netdev_event()` are the main dispatch points.
- Integration/risk notes: depends on `nfp_app_type` callbacks from `nfp_app.h`, representor helpers, and netdevice notifier semantics. The main risk surface is callback completeness and locking around `reprs[]` RCU updates versus RTNL/devlink lock expectations.
