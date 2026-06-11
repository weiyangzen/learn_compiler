# Research: sources/bpf-next/net/sched/cls_api.c

Source group: `group-004130-8647ce0660a7`
Grouped report: `Docs/researches/groups/group-004130-8647ce0660a7_research.md`

## `sources/bpf-next/net/sched/cls_api.c`
- Purpose: core traffic-classifier control plane for TC. It registers classifier kinds, owns `tcf_block`/`tcf_chain`/`tcf_proto` lifecycles, drives netlink handlers for filter and chain CRUD/dump, runs runtime classification via `tcf_classify()`, and mediates action/offload integration.
- Important symbols: global classifier registry `tcf_proto_base`; destroy-tracking hash via `tcf_proto_signal_destroying()/destroyed()`; chain/block refcounting in `tcf_chain_get/put()` and `tcf_block_get/put[_ext]()`; filter insertion/removal via `tcf_chain_tp_*`; classifier execution in `__tcf_classify()`; netlink entry points `tc_new_tfilter()`, `tc_del_tfilter()`, `tc_get_tfilter()`, `tc_ctl_chain()`, dump paths, and init `tc_filter_init()`.
- Configuration-sensitive behavior: `CONFIG_NET_TC_SKB_EXT` enables miss-cookie xarray bookkeeping and skb extension resume/goto-chain state; `CONFIG_NET_CLS_ACT` enables action arrays, static key `tc_skb_ext_tc`, and many helpers; `CONFIG_MODULES` allows lazy classifier module autoload; qevent helpers are also behind `CONFIG_NET_CLS_ACT`.
- Dependencies: tightly coupled to rtnetlink/qdisc APIs, `tcf_proto_ops` implementations from individual classifiers, tc action subsystems (`tcf_exts_*`, `tc_setup_*`), hardware offload callbacks (`flow_block_offload`, `ndo_setup_tc`, indirect flow offload), and netns-local block indexing through `idr`.
- Integration role: this file is the contract surface all classifiers plug into. Classifier modules expose `tcf_proto_ops`; qdiscs/classes expose blocks; drivers receive replayable offload callbacks; userspace manipulates everything through RTM_NEW/DEL/GETTFILTER and RTM_NEW/DEL/GETCHAIN.
- Risks: heavy concurrency and lifetime complexity around RTNL vs per-chain mutexes vs RCU; `-EAGAIN` replay paths exist both for module autoload and concurrent flush/destroy races; offload state accounting (`offloadcnt`, `lockeddevcnt`, `nooffloaddevcnt`) must stay balanced; miss-cookie validation intentionally drops packets on stale cookie/chain/exts mismatches.
- Study notes: track one object graph first: `block -> chain -> proto -> classifier-private root/filter`. Then trace one netlink add path, one delete path, and one packet path through `tcf_classify()`. The offload helpers near `tc_setup_cb_*()` are effectively the hardware ABI layer.
