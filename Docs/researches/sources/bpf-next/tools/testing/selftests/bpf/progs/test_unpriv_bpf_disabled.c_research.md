# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_unpriv_bpf_disabled.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_unpriv_bpf_disabled.c`
- Purpose/integration: checks behavior relevant to `unprivileged_bpf_disabled`, especially event output and map availability.
- Key symbols/deps/risks: many map types are declared (`array`, `percpu_array`, `hash`, `percpu_hash`, `perfbuf`, `ringbuf`, `prog_array`), but the active logic is just `sys_nanosleep_enter()` emitting to perfbuf and ringbuf when `test_pid` matches. The extra maps exist so the loader/tests can probe object-wide permissions.
