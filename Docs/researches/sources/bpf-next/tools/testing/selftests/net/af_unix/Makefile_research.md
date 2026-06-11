# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/Makefile

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/Makefile`
Build file for AF_UNIX-specific net selftests. It imports compiler capability helpers from `scripts/Makefile.compiler`, adds kernel-header include paths and an optional `-Wflex-array-member-not-at-end`, and registers several generated tests such as `diag_uid`, `msg_oob`, and `unix_connreset`. Integration is limited to the AF_UNIX subset, but warnings and `../../lib.mk` determine reproducible selftest builds.
