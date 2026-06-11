# Research: sources/bpf-next/tools/testing/selftests/seccomp/Makefile

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/seccomp/Makefile`
Purpose: builds seccomp selftest binaries `seccomp_bpf` and `seccomp_benchmark`. Key config: `CFLAGS += -Wl,-no-as-needed -Wall $(KHDR_INCLUDES)`, `LDFLAGS += -lpthread`, `LDLIBS += -lcap`, `include ../lib.mk`. Integration: standard selftests build with extra linker flags for seccomp/capability usage. Study note: benchmark is treated as a generated test program even though its header notes it is not strictly a correctness test.
