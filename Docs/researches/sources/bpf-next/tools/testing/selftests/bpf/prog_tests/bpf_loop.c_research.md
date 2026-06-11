# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_loop.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_loop.c`
- Purpose: validates the `bpf_loop` helper across nominal, early-stop, null-context, invalid-flag, nested-call, dynamic-callback, and stack/map-update scenarios.
- Important symbols: `check_nr_loops()`, `check_callback_fn_stop()`, `check_null_callback_ctx()`, `check_invalid_flags()`, `check_nested_calls()`, `check_non_constant_callback()`, `check_stack()`.
- Dependencies/config: `bpf_loop.skel.h`, a triggerable attached program, and one map used by the stack test.
- Integration role: confirms helper return values and side effects are correctly surfaced in BSS and that verifier/runtime support nested loops and non-constant callback dispatch.
- Risks/study notes: `nr_loops = -1` is intentionally used as an overflow/max-limit test expecting `-E2BIG`. The stack test is less about looping semantics and more about safe stack/map interactions inside repeated callbacks.
