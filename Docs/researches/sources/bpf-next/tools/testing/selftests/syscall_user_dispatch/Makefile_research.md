# Research: sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/Makefile

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/syscall_user_dispatch/Makefile`
Purpose: build description for syscall user dispatch selftests. Important symbols/config: `top_srcdir`, `INSTALL_HDR_PATH`, `LINUX_HDR_PATH`, `CFLAGS += -Wall -I$(LINUX_HDR_PATH)`, and `TEST_GEN_PROGS := sud_test sud_benchmark`. Dependencies/integration: pulls in generated kernel UAPI headers and includes `../lib.mk` for kselftest build rules. Risks/study notes: header path wiring matters because these tests target relatively new prctl/UAPI interfaces.
