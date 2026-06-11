# Research: sources/bpf-next/net/netfilter/xt_RATEEST.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_RATEEST.c`
- Purpose: `RATEEST` target updating named rate estimators attached to net namespaces.
- Key symbols: per-net `struct xt_rateest_net` hash table, `xt_rateest_lookup/put`, `xt_rateest_tg()`, estimator creation via `gen_new_estimator`.
- Dependencies: generic stats estimator API, per-net subsystem registration, name hashing with `jhash`.
- Integration role: side-effect target feeding packet/byte counters into reusable estimators for later matching/policy.
- Risks/study notes: named estimators are shared by reference count; existing estimator parameters must match if reused; deferred free uses `kfree_rcu` after estimator kill.
