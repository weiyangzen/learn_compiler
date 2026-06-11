# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton_lib.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subskeleton_lib.c`
- Purpose/integration: library-style BPF object exposing globals, maps, a weak symbol, an external map reference, and a callable routine used by the subskeleton test.
- Key symbols/deps/risks: `var1..var7`, `map1`, external `map2`, weak `var5`, function pointer `fn_ptr`, and `lib_routine()`. `lib_routine()` updates external `map2` and sums many globals into `libout1`, making this file a relocation/linkage exercise more than a runtime one.
