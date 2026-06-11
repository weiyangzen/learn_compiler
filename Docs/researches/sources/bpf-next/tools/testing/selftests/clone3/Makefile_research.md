# Research: sources/bpf-next/tools/testing/selftests/clone3/Makefile

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/Makefile`
Purpose: build manifest for clone3-related selftests. Important configuration: `CFLAGS += -g -std=gnu99 $(KHDR_INCLUDES)`, `LDLIBS += -lcap`, and `TEST_GEN_PROGS` listing `clone3`, `clone3_clear_sighand`, `clone3_set_tid`, and `clone3_cap_checkpoint_restore`. Dependencies: selftests `lib.mk`, kernel headers, and libcap for capability manipulation tests. Integration role: defines which binaries are produced and links capability support only once at the directory level. Risks: directory-wide `-lcap` means even non-capability tests link against libcap availability. Study notes: no custom per-target rules; behavior is largely delegated to the shared selftest build system.
