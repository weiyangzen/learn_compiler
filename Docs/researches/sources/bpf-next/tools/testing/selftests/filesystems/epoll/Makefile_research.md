# Research: sources/bpf-next/tools/testing/selftests/filesystems/epoll/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/epoll/Makefile`
Purpose: build rule for the epoll wakeup regression suite.

Important symbols/configuration: `LDLIBS += -lpthread`, `TEST_GEN_PROGS := epoll_wakeup_test`, and kernel header includes.

Dependencies/integration: threaded tests require pthreads; otherwise standard selftests integration.

Risks/study notes: none in the build file itself.
