# Research: sources/bpf-next/tools/testing/selftests/drivers/ntsync/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/ntsync/Makefile`
Purpose: build manifest for the `ntsync` userspace test binary. Important configuration: `TEST_GEN_PROGS := ntsync`, kernel header includes via `$(KHDR_INCLUDES)`, and `-lpthread` for multithreaded wait/wake tests. Integration role: compiles one standalone C harness against kernel UAPI headers. Risks/study notes: straightforward; correctness is in `ntsync.c`.
