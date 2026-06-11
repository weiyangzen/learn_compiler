# Research: sources/bpf-next/tools/testing/selftests/openat2/Makefile

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/Makefile`
Purpose: builds the openat2 selftests with sanitizer coverage enabled. Important configuration: `CFLAGS += -Wall -O2 -g -fsanitize=address -fsanitize=undefined`, `TEST_GEN_PROGS := openat2_test resolve_test rename_attack_test`, clang-vs-gcc handling for `-static-libasan`, and `LOCAL_HDRS += helpers.h`. Dependencies/integration: includes `../lib.mk` and forces `helpers.c` as a shared dependency for all generated test programs. Risks/study notes: sanitizers are part of the test contract here, so failures may expose both kernel ABI bugs and userspace UB.
