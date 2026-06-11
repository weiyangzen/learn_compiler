# Research: sources/bpf-next/tools/testing/selftests/net/lib/sh/defer.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/sh/defer.sh`
Shell defer/cleanup stack with nested scopes: stores deferred commands in associative arrays keyed by scope/track, supports default vs priority tracks, and executes cleanup in reverse order via `defer_scope_pop()` or `in_defer_scope()`. It depends on Bash arrays/`eval` and integrates directly with `lib.sh`’s `tests_run()` and the `adf_*` helpers that schedule rollback commands. Risks: every deferred command is stored as shell-quoted text then `eval`’d later, so quoting correctness is critical; global scope IDs also make reentrancy limited. Study note: priority cleanups run before default cleanups within a scope.
