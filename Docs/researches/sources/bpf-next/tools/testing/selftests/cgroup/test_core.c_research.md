# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_core.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_core.c`
- Purpose: broad cgroup-core semantics test suite covering topology rules, migration, populated state, clone-into-cgroup, destroy races, and permission checks.
- Important symbols: individual `test_cgcore_*` functions encode distinct kernel invariants; `setup_named_v1_root()` provides fallback coverage on named v1 hierarchies when v2 is unavailable; the `tests[]` table drives `ksft` reporting.
- Dependencies: the entire `cgroup_util` layer, pthreads for thread migration tests, `clone()`/`clone3()` helpers, mount APIs for v1 fallback.
- Integration role: core behavioral regression suite independent of any one controller, though many cases are v2-only and skip under `cg_test_v1_named`.
- Risks: some tests intentionally depend on precise errno contracts like `EOPNOTSUPP`, `EACCES`, `ENOENT`; permission tests mutate euid and cgroup namespace state and are fragile on restricted systems.
- Study notes: the strongest conceptual groups are topology (`threaded/domain`), migration (`proc` vs thread), and authority-at-open-time tests.
