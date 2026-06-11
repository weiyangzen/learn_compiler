# Research: sources/bpf-next/include/linux/damon.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/damon.h`
- Purpose: primary public kernel header for DAMON (Data Access MONitor) core types and APIs. It defines the monitoring model (`damon_ctx` -> targets -> regions), DAMOS action schemes, quota/watermark/filter logic, and the low-level ops contract used by address-space-specific backends.
- Important symbols/config: `DAMON_MIN_REGION_SZ`, `DAMOS_MAX_SCORE`; core structs `damon_region`, `damon_target`, `damon_ctx`, `damon_attrs`; scheme structs `damos`, `damos_quota`, `damos_watermarks`, `damos_filter`; ops vtable `damon_operations`; config gate `#ifdef CONFIG_DAMON` switches real APIs vs declarations absent entirely.
- Dependencies/integration: depends on kernel list/mutex/completion/task infrastructure, memcg IDs, random sampling, and VM concepts like `PAGE_SIZE`. Integrates with backend implementations via `enum damon_ops_id` and callback table, and with policy/application code via scheme lists, filters, quota goals, and safe cross-thread callbacks (`damon_call`, `damos_walk`).
- Risks/study notes: this is state-heavy and concurrency-sensitive; comments explicitly require non-kdamond threads to mutate `damon_ctx` only through safe APIs. Several fields are marked “private” but still exposed in the struct layout, so out-of-tree code can misuse invariants. Scheme behavior is highly config/backend dependent: some actions and filter types are only supported by specific ops backends.
