# Research: sources/bpf-next/tools/testing/selftests/coredump/Makefile

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/coredump/Makefile`
Purpose: build manifest for coredump selftests and shared helper linkage. Important configuration: `CFLAGS += -Wall -O0 -g $(KHDR_INCLUDES) $(TOOLS_INCLUDES)`, `TEST_GEN_PROGS` for `stackdump_test`, `coredump_socket_test`, `coredump_socket_protocol_test`, `TEST_FILES := stackdump`, and per-target dependencies on `coredump_test_helpers.c`. Dependencies: selftests `lib.mk`, helper C file, and runtime stackdump script. Integration role: ensures each coredump test binary links in shared socket/protocol helpers. Risks: no explicit library list shown here, so helper dependencies must be satisfied through common build environment. Study notes: `-O0` is likely intentional for crash/stack-related observability.
