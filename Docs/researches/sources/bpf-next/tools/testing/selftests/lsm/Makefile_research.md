# Research: sources/bpf-next/tools/testing/selftests/lsm/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/Makefile`
Purpose: build rules for three LSM syscall selftests with shared helper object.

Important symbols/configuration: `CFLAGS += -Wall -O2 $(KHDR_INCLUDES)`; `LOCAL_HDRS += common.h`; `TEST_GEN_PROGS` lists `lsm_get_self_attr_test`, `lsm_list_modules_test`, `lsm_set_self_attr_test`; explicit dependencies add `common.c`; `EXTRA_CLEAN` removes `common.o`.

Dependencies: `../lib.mk`, installed kernel headers with `linux/lsm.h`.

Integration role: compiles standalone harness binaries covering new LSM syscalls.

Risks: comment requires prior `headers_install`; stale headers would break syscall/constant alignment.

Study notes: explicit per-target dependencies ensure shared helper recompilation without hand-written linker rules.
