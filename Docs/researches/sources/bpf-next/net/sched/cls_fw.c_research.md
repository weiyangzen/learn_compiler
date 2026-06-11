# Research: sources/bpf-next/net/sched/cls_fw.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/cls_fw.c`
Purpose: simple tc classifier mapping `skb->mark` (fwmark) to class/action entries, with a legacy fallback mode that classifies directly from the mark when no hash table exists.

Important symbols/configuration: `fw_head` holds a global mask and 256-bucket hash table; `fw_filter` stores `id`, optional input ifindex match, class result, actions, and RCU work. `fw_hash()` folds mark bits into `HTSIZE`. `fw_policy` exposes classid, indev, and mask.

Dependencies: tc action framework (`tcf_exts_*`), tc filter/class binding, rtnl/RCU pointer access, and netlink parsing. No hardware offload hooks here.

Integration role: `fw_classify()` masks `skb->mark`, walks the bucket, optionally checks ingress device, then executes actions. `fw_change()` either updates legacy mode, creates the hash head lazily, or replaces/inserts filters. `fw_dump()` exposes current mask, classid, indev, and actions.

Risks: one mask per classifier instance is enforced globally and update attempts with a mismatched mask fail; replacement uses list surgery under RTNL but no per-filter refcounting; legacy mode is intentionally incompatible with shared blocks.

Study notes: understand the two modes first: hash-table mode (`tp->root != NULL`) versus old direct-mark mode (`tp->root == NULL`). The key behavior is concentrated in `fw_classify()`, `fw_set_parms()`, and `fw_change()`.
