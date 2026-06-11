# Research: sources/bpf-next/tools/testing/selftests/core/Makefile

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/core/Makefile`
Purpose: build manifest for core syscall selftests. Important configuration: `CFLAGS += -g $(KHDR_INCLUDES)` and `TEST_GEN_PROGS := close_range_test unshare_test`. Dependencies: shared `lib.mk` and kernel headers for close-range-related tests. Integration role: defines the two produced binaries covering `close_range()` and `unshare(CLONE_FILES)` edge cases. Risks: minimal; build settings are straightforward. Study notes: this directory reuses the clone3 helper header for shared-child tests.
