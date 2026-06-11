# Research: sources/bpf-next/drivers/md/dm-cache-background-tracker.h

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-background-tracker.h`
- Purpose: public internal header for the background tracker used by DM cache policies/core.
- Important symbols/configuration: `struct bt_work` embeds both list/rbtree linkage and `struct policy_work`; exported tracker lifecycle and queue/issue/complete APIs; `extern struct kmem_cache *btracker_work_cache`.
- Dependencies: `dm-cache-policy.h` and kernel list/rbtree types via included headers.
- Integration role: defines the ownership model for background work. `btracker_queue()` copies caller-provided work, `btracker_issue()` returns a tracker-owned pointer, and `btracker_complete()` must receive that same pointer back.
- Risks: the “no locking” contract is easy to violate. `btracker_work_cache` initialization is external to this file pair, so misuse before setup would break allocation paths.
- Study notes: comments clarify the intended split: policy decides work, core performs it, tracker preserves ordering/dedup state in between.
