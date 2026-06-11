# Research: sources/bpf-next/tools/testing/selftests/net/can/Makefile

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/can/Makefile`
- Purpose: kselftest build glue for the CAN raw-filter test.
- Important configuration: `CFLAGS` adds warnings, debug info, kernel UAPI headers from `$(top_srcdir)/usr/include`, and `$(KHDR_INCLUDES)`; `TEST_PROGS := test_raw_filter.sh`; `TEST_GEN_FILES := test_raw_filter`.
- Dependencies/integration: includes `../../lib.mk`, so build/run behavior is driven by the shared kselftest framework.
- Risks/study notes: minimal file; the main thing to notice is that the shell wrapper is the runnable test, while `test_raw_filter` is a generated helper binary.
