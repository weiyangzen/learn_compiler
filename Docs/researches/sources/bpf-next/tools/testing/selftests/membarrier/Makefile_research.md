# Research: sources/bpf-next/tools/testing/selftests/membarrier/Makefile

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/membarrier/Makefile`
Purpose: build two membarrier syscall test binaries.

Important symbols/configuration: `CFLAGS += -g $(KHDR_INCLUDES)`, `LDLIBS += -lpthread`, `TEST_GEN_PROGS := membarrier_test_single_thread membarrier_test_multi_thread`.

Dependencies: `../lib.mk`, pthreads, kernel membarrier headers.

Integration role: shared header plus two small frontends for single-threaded and multi-threaded membarrier coverage.

Risks: plan counts in binaries must stay aligned with helper behavior.

Study notes: almost all logic lives in the shared header implementation.
