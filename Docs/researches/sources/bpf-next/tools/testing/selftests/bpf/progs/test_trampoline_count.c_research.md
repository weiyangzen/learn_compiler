# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_trampoline_count.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_trampoline_count.c`
- Purpose/integration: tiny trampoline-count test object with one `fentry`, one `fmod_ret`, and one `fexit` program against the same kernel function.
- Key symbols/deps/risks: no internal state; meant to verify trampoline bookkeeping across multiple attach types.
