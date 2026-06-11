# Research: sources/bpf-next/tools/testing/selftests/sparc64/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sparc64/Makefile`
Purpose: top-level sparc64 selftest dispatcher that only does real work on sparc64 and otherwise turns the directory into a no-op. Important configuration: architecture normalization, `SUBDIRS := drivers`, `TEST_PROGS := run.sh`, custom `all`, `INSTALL_RULE`, and `CLEAN`. Dependencies/integration: recursively builds subdirectories under `$(OUTPUT)` and optionally copies per-subdir shell runners. Risks/study notes: architecture gating is shell-based and broad; on non-sparc64 systems the directory intentionally suppresses normal kselftest behavior.
