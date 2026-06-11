# Research: sources/bpf-next/mm/damon/tests/core-kunit.h

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/tests/core-kunit.h`
- Purpose: KUnit coverage for DAMON core data structures, region management, attrs validation, scheme/quota/filter commit logic, and several scoring/filtering helpers.
- Important symbols/config: tests around `damon_new_region/target/ctx`, `damon_set_regions`, `damon_commit_ctx`, `damos_commit_*`, `damos_filter_match`, `damon_apply_min_nr_regions`, and `damos_set_filters_default_reject`.
- Dependencies: KUnit plus internal DAMON symbols, including direct access to globals like `damon_registered_ops` under lock.
- Integration role: executable specification for many internal invariants, especially commit/translation behavior used indirectly by sysfs and module consumers.
- Risks: tests intentionally rely on internal layout/state and sometimes mutate global registration state, so they are tightly coupled to implementation details.
- Study notes: the quota/filter/destination commit tests are especially useful for understanding how user-provided scheme state is copied and normalized.
