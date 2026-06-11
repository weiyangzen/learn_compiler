# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subskeleton.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/subskeleton.c`
- Purpose: demonstrates subskeleton use both from a full generated skeleton and from generic `bpf_object` APIs.
- Important symbols: `subskeleton_lib_setup()` mutates lib rodata/data/bss through `test_subskeleton_lib.subskel.h`; `subskeleton_lib_subresult()` reads back linked maps/program handles and computed values; `subtest_skel_subskeleton()` and `subtest_obj_subskeleton()` exercise the two loading styles.
- Dependencies: `test_subskeleton.skel.h`, `test_subskeleton_lib.subskel.h`, libbpf object-map initial-value APIs.
- Integration role: showcases how a subskeleton can access a subset of object state layered on an already-opened/loaded object.
- Risks/study notes: object-memory path manually manipulates `.rodata` and `.bss`, so misuse of sizes or map names would break silently; one assertion mistakenly checks `rodata` instead of `bss` pointer after fetching `.bss`.
