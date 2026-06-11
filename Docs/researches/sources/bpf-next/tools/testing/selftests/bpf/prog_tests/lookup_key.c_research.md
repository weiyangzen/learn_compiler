# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_key.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_key.c`
- Purpose: validates keyring lookup/release kfuncs from BPF, including skip behavior when the kernel lacks the kfuncs.
- Important symbols/config: custom `libbpf_print_cb()` watches for unresolved externs `bpf_lookup_user_key`, `bpf_key_put`, `bpf_lookup_system_key`; test mutates `.bss` fields `monitored_pid`, `key_serial`, `flags`, and `key_id` and uses `bpf_prog_get_next_id()` as the trigger.
- Dependencies/integration: depends on Linux keyring constants (`KEY_SPEC_THREAD_KEYRING`, `KEY_LOOKUP_CREATE`, `KEY_LOOKUP_PARTIAL`) and `test_lookup_key.skel.h`.
- Risks/study notes: uses libbpf log interception as feature detection instead of probing support directly; assertions focus on syscall success/failure, not returned key contents.
