# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton.c`
- Purpose/integration: top-level object for subskeleton/library linking tests, consuming library code and overriding a weak data symbol.
- Key symbols/deps/risks: `rovar1`, `out1`, overriding `var5 = 5`, external `CONFIG_BPF_SYSCALL`, and `lib_routine()`. `handler1` multiplies the library routine result by `rovar1`, so user space can validate linked global/data relocation behavior.
