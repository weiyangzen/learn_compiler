# Research: sources/bpf-next/tools/testing/selftests/signal/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/signal/Makefile`
Purpose: builds the signal selftests `mangle_uc_sigmask` and `sas`. Important configuration: simple `CFLAGS = -Wall`, `TEST_GEN_PROGS` list, and inclusion of `../lib.mk`. Dependencies/integration: relies on kselftest build framework for compile/run/install behavior. Risks/study notes: intentionally minimal; per-test portability is handled in source, not here.
