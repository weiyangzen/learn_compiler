# Research: sources/bpf-next/tools/testing/selftests/tty/Makefile

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tty/Makefile`
Purpose: builds two TTY selftests and links `tty_tiocsti_test` against `libcap`. Important configuration: `TEST_GEN_PROGS := tty_tstamp_update tty_tiocsti_test`, global `LDLIBS += -lcap`, and an explicit target-specific `LDLIBS` line for `tty_tiocsti_test`. Integration role: standard selftest build file with one extra library dependency. Study note: both global and target-specific `-lcap` are present; redundant but harmless.
