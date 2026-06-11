# Research: sources/bpf-next/include/linux/folio_batch.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/folio_batch.h`
- Purpose: small fixed-capacity container for batching folio operations.
- Important symbols:
  - `FOLIO_BATCH_SIZE` is 31, chosen to keep struct size power-of-two aligned.
  - `struct folio_batch` stores count/index state plus `percpu_pvec_drained`.
  - Inline helpers: init/reinit, count/space, add, and queue-style `folio_batch_next()`.
  - External helpers: `__folio_batch_release()` and `folio_batch_remove_exceptionals()`.
- Dependencies: only `struct folio` forward declaration and basic types.
- Integration role: amortizes page-cache/VM operations by moving groups of folios around instead of singletons.
- Risks: `folio_batch_add()` does not bounds-check; callers must guard with `folio_batch_space()`. Reinit does not clear pointers.
- Study notes: “exceptional entries” are intentionally allowed, so not every entry is guaranteed to be a normal folio pointer until filtered.
