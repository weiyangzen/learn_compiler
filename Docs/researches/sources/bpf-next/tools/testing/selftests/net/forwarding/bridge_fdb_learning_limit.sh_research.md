# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_learning_limit.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_fdb_learning_limit.sh`
- Purpose: validates bridge learned-FDB accounting (`fdb_n_learned`) and enforcement of `fdb_max_learned`.
- Important symbols/configuration: `FDB_LIMIT=8`, `NUM_PKTS=16`, `FDB_TYPES` table classifies learned/static/user/extern_learn/local behavior; helpers `fdb_get_n_learned()`, `fdb_fill_learned()`, `fdb_add()` / `fdb_del()`, `check_accounting_*`, `check_limit_*`.
- Dependencies: forwarding `lib.sh`; `bridge`; `ip link` bridge attributes with `fdb_max_learned`; `jq`; packet generation through regular ping and host MAC rewriting.
- Integration role: checks both statistics and admission policy, including whether non-learned entry types count toward the learned limit or override learned state.
- Risks: learning relies on actual bridge forwarding side effects and short sleeps. MAC mutation of `$h1` is stateful and must be restored carefully. Capability detection depends on both iproute2 and kernel exposing bridge JSON fields.
- Study notes: this script is valuable for understanding the difference between “FDB entry exists” and “entry counts toward learned quota”; the `FDB_TYPES` table is the core model.
