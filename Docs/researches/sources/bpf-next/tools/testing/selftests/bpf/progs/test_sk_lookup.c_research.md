# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_lookup.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_lookup.c`
Large `sk_lookup` and `sk_reuseport` test matrix covering pass/drop, ifindex checks, IP/port redirection, no-reuseport assignment, replacement rules, null assignment, context `ctx->sk` access, narrow loads from context fields, and multi-program chaining side effects. Important symbols are `redir_map`, `run_map`, constants for source/destination addresses, and programs like `redir_port`, `sk_assign_eexist`, `access_ctx_sk`, and `ctx_narrow_access`. It integrates as broad socket-lookup API coverage; the main study point is the mix of assignment semantics, context-field ABI checks, and harness-observable side effects.
