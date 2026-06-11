# Research: sources/bpf-next/drivers/net/wireguard/selftest/allowedips.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/selftest/allowedips.c`
Purpose: `DEBUG`-only selftests for the allowed IP trie, including deterministic cases, removal semantics, list export checks, optional graphviz output, and expensive randomized differential testing against a naive implementation. Important symbols: `wg_allowedips_selftest`, helper macros `insert/remove/test`.
Dependencies/integration: validates code not shown here (`allowedips.*`) but uses visible peer list linkage and refcount expectations. Risks/study notes: randomized mode is intentionally slow and opt-in; tests document expected mask normalization, longest-prefix behavior, and peer-linked allowedips enumeration.
