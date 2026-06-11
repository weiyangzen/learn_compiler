# Research: sources/bpf-next/mm/damon/core.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/damon/core.c`
- Purpose: main DAMON framework implementation: context/target/region lifecycle, operations registration, scheme/quota/filter management, runtime commit/update paths, and the `kdamond` worker loop.
- Important symbols: ops registry via `damon_register_ops()`/`damon_select_ops()`; constructors/destructors for regions, targets, schemes, filters, quota goals, contexts; live reconfiguration via `damon_commit_ctx()`; control APIs `damon_start()`, `damon_stop()`, `damon_call()`, `damos_walk()`; worker internals `kdamond_fn()`, region merge/split logic, quota tuning, watermark gating.
- Dependencies: kernel threads, completions, lists, tracing, memory accounting/PSI/NUMA helpers, backend callbacks in `ctx->ops`, and KUnit inclusion at file end. Many semantics depend on public `linux/damon.h` types/macros not shown here.
- Integration role: provides the generic engine that backends populate and policy modules configure. It separates core filters from ops-handled filters, manages scheduling of schemes by sample/aggregation intervals, and handles exclusive vs shared running contexts.
- Risks: many mutating operations assume “safe contexts” on the worker thread; `maybe_corrupted` is used as a guard during live commits. Partial failure in `damos_commit_dests()` explicitly leaves destination schemes only safe to destroy, not reuse. Region splitting/merging and live attr conversion are correctness-sensitive.
- Study notes: key concepts are `sample_interval`/`aggr_interval`, `nr_accesses` vs `nr_accesses_bp`, `age`, quota `esz`, watermark activation, and the way `damon_call()` is used to serialize online updates onto `kdamond`.
