# Research: sources/bpf-next/tools/testing/selftests/sched_ext/util.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/util.c`
Purpose: tiny file utility layer for sched_ext tests. Key symbols: `read_text()`, `write_text()`, `file_read_long()`, `file_write_long()`. Integration: used by hotplug tests to manipulate sysfs CPU online files. Risks/study notes: `write_text()` always uses `O_APPEND`, which is fine for many sysfs one-value files but is still a non-obvious choice; callers treat any nonpositive write/read as failure.
