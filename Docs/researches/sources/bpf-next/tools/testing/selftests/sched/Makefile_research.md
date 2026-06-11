# Research: sources/bpf-next/tools/testing/selftests/sched/Makefile

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched/Makefile`
Purpose: builds the `cs_prctl_test` scheduler selftest. Key config: adds `-no-integrated-as` for clang, `CFLAGS += -O2 -Wall -g -I./ $(KHDR_INCLUDES) -Wl,-rpath=./`, `LDLIBS += -lpthread`, and declares both `TEST_GEN_FILES` and `TEST_PROGS`. Integration: standard `lib.mk` build, but explicitly links pthreads because the test clones threads/processes. Study note: `-Wl,-rpath=./` is unusual in selftests and suggests expected local runtime library resolution.
