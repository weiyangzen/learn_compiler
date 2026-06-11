# Research: sources/bpf-next/tools/testing/selftests/tdx/Makefile

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tdx/Makefile`
Purpose: build rule for the TDX guest selftest binary. Important configuration is `CFLAGS += -O3 -Wl,-no-as-needed -Wall $(KHDR_INCLUDES) -static` and `TEST_GEN_PROGS := tdx_guest_test`, with shared selftests build logic from `../lib.mk`. Integration role: registers a single statically linked kselftest executable. Risks/study notes: static linking can make dependency resolution stricter on some build environments.
