# Research: sources/bpf-next/block/bfq-cgroup.c

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/block/bfq-cgroup.c`
BFQ scheduler’s blk-cgroup integration layer. It wires BFQ groups to blkcg policy data, maintains per-cgroup statistics, exposes cgroup files, and handles queue migration when a process changes cgroup or a group goes offline.

Important symbols:
- Debug stats helpers under `CONFIG_BFQ_CGROUP_DEBUG`: `bfq_stat_*`, flag helpers for waiting/idling/empty state, time/queue-depth accounting.
- Group/policy conversion helpers: `pd_to_bfqg()`, `bfqg_to_blkg()`, `blkg_to_bfqg()`, `bfqg_parent()`, `bfqq_group()`.
- Refcounting/lifetime: `bfqg_get()`, `bfqg_put()`, `bfqg_and_blkg_get()`, `bfqg_and_blkg_put()`.
- Policy object lifecycle: `bfq_cpd_alloc/free()`, `bfq_pd_alloc/init/free/reset_stats()`, `blkcg_policy_bfq`.
- Migration/reparenting: `bfq_bic_update_cgroup()`, `__bfq_bic_change_cgroup()`, `bfq_bfqq_move()`, `bfq_pd_offline()`, `bfq_reparent_active_queues()`.
- User-visible cgroup knobs: `bfq.weight`, `bfq.weight_device`, plus many stats files in legacy mode and debug builds.

Dependencies/integration:
- Deeply coupled with BFQ internals (`bfq-iosched.h`, scheduler lock, service trees, entities, queues) and the block cgroup framework (`blkcg`, `blkg_policy_data`, `blkg_rwstat_*`).
- Build behavior depends on `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG`; stubbed no-op implementations are provided when disabled.
- Statistics are exported through cgroup file tables `bfq_blkcg_legacy_files[]` and `bfq_blkg_files[]`.

Risks:
- Queue migration is tricky because queues may be merged/cooperative, in service, idle, or pending; `bfq_sync_bfqq_move()` handles broken merge chains conservatively by detaching.
- Lifetime management spans BFQ group refs and blkcg_gq refs simultaneously; mistakes would create UAFs during cgroup offlining.
- Some recursive stat collection assumes queue lock protection and online descendants.

Study notes:
- `bfq_link_bfqg()` lazily hooks blkcg groups into BFQ’s private hierarchy.
- Offline handling does not preserve post-offline completions; the comment explicitly accepts lost stats after `bfqg_stats_xfer_dead()`.
- Comparing the enabled and stubbed halves is useful to see the minimal contract BFQ core expects from cgroup support.
