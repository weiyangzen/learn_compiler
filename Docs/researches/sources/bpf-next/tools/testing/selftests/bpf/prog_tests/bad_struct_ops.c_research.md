# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bad_struct_ops.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bad_struct_ops.c`
- Purpose: negative tests for struct_ops loading failures and libbpf diagnostics.
- Important symbols: `invalid_prog_reuse()` captures libbpf logs and matches the “invalid reuse of prog” message; `unused_program()` checks that an unreferenced struct_ops program still autoloads and then fails load.
- Dependencies/config: requires `start_libbpf_log_capture()` / `stop_libbpf_log_capture()`, and generated skeletons `bad_struct_ops.skel.h` / `bad_struct_ops2.skel.h`.
- Integration role: validates that loader-side struct_ops integrity checks emit stable, actionable messages.
- Risks/study notes: assertions depend on exact log substrings, so message wording changes can break the test without functional regressions. It is explicitly testing loader diagnostics, not runtime behavior.
