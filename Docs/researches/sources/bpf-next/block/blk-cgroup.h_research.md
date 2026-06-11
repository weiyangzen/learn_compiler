# Research: sources/bpf-next/block/blk-cgroup.h

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/blk-cgroup.h`
- Purpose: private blkcg core header defining internal blkcg/blkg/policy data structures, helper APIs, iteration macros, delay helpers, and no-op fallbacks when `CONFIG_BLK_CGROUP` is disabled.
- Important symbols/configuration: `struct blkcg_gq`, `struct blkcg`, `struct blkg_policy_data`, `struct blkcg_policy_data`, `struct blkcg_policy`, `struct blkg_conf_ctx`, plus helper macros `blkg_for_each_descendant_pre/post`. `CONFIG_BLK_CGROUP_PUNT_BIO`, `CONFIG_BLK_CGROUP_FC_APPID`, and `CONFIG_CGROUP_WRITEBACK` add fields/behavior.
- Key logic: inline helpers define the common operating model: `blkg_lookup`, `blkg_get/tryget/put`, policy enable checks, root-blkg issuing rules for metadata/swap I/O, congestion/delay accounting, and mergeability constraints that require identical blkg and root-issue mode.
- Dependencies: public `<linux/blk-cgroup.h>`, cgroup, kthread, blk-mq, llist, and private `blk.h`.
- Integration role: this is the contract consumed by blkcg core, BFQ, and any other blkcg-aware block policy. It exposes just enough structure for per-policy data embedding and fast-path bio accounting.
- Risks: many helpers assume external synchronization documented only in comments, especially `blkg_lookup` under RCU/queue lock and descendant traversal macros. The disabled-`CONFIG_BLK_CGROUP` stubs erase behavior entirely, so users must tolerate featureless builds.
- Study notes: read this alongside `blk-cgroup.c`; the header explains the intended abstractions, while the `.c` file shows lifetime and locking realities. The split between per-blkcg (`cpd`) and per-blkg (`pd`) data is the central design point.
