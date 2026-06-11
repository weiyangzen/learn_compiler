# Research: sources/bpf-next/net/dcb/dcbnl.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/dcb/dcbnl.c`
- Purpose: implements the DCB rtnetlink control plane for legacy CEE and IEEE DCBX operations, including GET/SET/DEL commands, device notifications, and software-maintained APP/rewrite tables.
- Important symbols/configuration:
  - UAPI validation: many `nla_policy` tables (`dcbnl_rtnl_policy`, `dcbnl_ieee_policy`, nested PFC/PG/BCN/APP policies).
  - Netlink dispatch: `reply_funcs[]`, `dcb_doit()`, `dcbnl_newmsg()`, `rtnl_msg_handler` registration in `dcbnl_init()`.
  - Driver-facing ops use `netdev->dcbnl_ops` extensively for state/capability/ETS/PFC/QCN/apptrust/reload-like operations.
  - Software fallback state: global `dcb_app_list`, `dcb_rewr_list`, protected by `dcb_lock`; helpers like `dcb_setapp()`, `dcb_ieee_setapp()`, `dcb_setrewr()`, lookup/mask-map builders.
  - Notifications: `dcbnl_ieee_notify()`, `dcbnl_cee_notify()`, and `call_dcbevent_notifiers()` on APP updates.
- Dependencies: rtnetlink/netlink core, `linux/dcbnl.h` UAPI, per-driver `dcbnl_ops`, and the local DCB event notifier chain.
- Integration role: this is the ABI boundary for userspace DCB management and the fallback in-kernel store when a driver does not fully own APP/rewrite tables.
- Risks/study notes:
  - The file is a large monolith with repeated parse/fill patterns; study by command family (`state`, `PFC`, `PG`, `BCN`, `IEEE`, `CEE`, `app`, `feature flags`) rather than linearly.
  - Visible asymmetry: `dcbnl_flush_dev()` only clears `dcb_app_list`, not `dcb_rewr_list`; with only this file visible, rewrite entries appear able to outlive `NETDEV_UNREGISTER`.
  - Many setters report success by echoing an error code attribute (`nla_put_u8(..., ret)` or `0`) rather than transactional rollback; partial driver-side changes may already have happened before a later step fails.
  - `dcb_getapp()` returns `0` both for “not found” and the invalid-priority bitmap case in comments; callers must understand that ambiguity.
