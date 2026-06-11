# Research: sources/bpf-next/net/sched/act_api.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_api.c`
- Purpose: central traffic-control action framework covering action registration, IDR-backed object lifetime, netlink create/get/delete, execution, and hardware offload plumbing.
- Important symbols: `tcf_action_exec()` runs an action array and handles `PIPE`, `REPEAT`, `JUMP`, and `GOTO_CHAIN`; `tcf_register_action()`/`tcf_unregister_action()` manage action types; `tcf_idr_*` functions own action object allocation/refcounting; `tcf_action_init()` builds arrays from netlink; `tc_ctl_action()` and `tc_dump_action()` are RTNL entry points; `tcf_action_offload_*()` bridges to flow offload.
- Dependencies/configuration: relies on `struct tc_action_ops` implementations supplied by individual actions, IDR/mutex/RCU/module lifetime machinery, rtnetlink, and optional fragment-xmit hook via `tcf_frag_xmit_count`.
- Integration role: every standalone tc action module plugs into this file’s registration, object storage, dumping, and destroy/offload flow.
- Risks: lifetime rules are intricate because references, bind counts, module refs, IDR placeholders, and RCU cleanup all interact; netlink module autoload returns `-EAGAIN` intentionally after `request_module()`; `SKIP_HW`/`SKIP_SW` flag validation and action/filter compatibility checks are easy to misread.
- Study notes: follow `tcf_action_init()` for create paths and `tcf_action_exec()` for datapath behavior; those two functions explain most of the framework contract.
