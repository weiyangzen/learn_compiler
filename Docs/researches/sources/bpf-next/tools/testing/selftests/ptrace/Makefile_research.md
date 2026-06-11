# Research: sources/bpf-next/tools/testing/selftests/ptrace/Makefile

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptrace/Makefile`
- Purpose: build manifest for ptrace selftests.
- Important symbols/configuration: forces `-std=c99 -pthread -Wall $(KHDR_INCLUDES)` and lists generated test progs `get_syscall_info set_syscall_info peeksiginfo vmaccess get_set_sud`.
- Dependencies/integration: standard `../lib.mk`.
- Risks/study notes: pthread is needed by `vmaccess`; other tests primarily use the harness.
