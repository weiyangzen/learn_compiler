# Research: sources/bpf-next/lib/test_static_keys.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_static_keys.c`
Purpose: validation module for static key semantics across old/new APIs and internal/external keys, including branch helpers and runtime inversion.

Important symbols/configuration: `test_key_func` generates wrappers for `static_key_true/false` and `static_branch_likely/unlikely`; `struct test_key` records expected initial state, the key pointer, and the probing function. `verify_keys()` checks both `static_key_enabled()` and branch helper behavior; `invert_keys()` toggles each unique key once per pass.

Dependencies/integration: depends on jump-label infrastructure and the exported symbols from `test_static_key_base.c`.

Risks: assumes external fixture module has already inverted the `base_inv_*` keys. Failures can arise from load-order/setup issues as well as static-key logic regressions.

Study notes: this is a compact compatibility matrix between legacy and modern static-key APIs. The paired likely/unlikely probes are the most useful part when studying branch macro correctness.
