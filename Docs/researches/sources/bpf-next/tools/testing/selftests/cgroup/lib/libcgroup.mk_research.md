# Research: sources/bpf-next/tools/testing/selftests/cgroup/lib/libcgroup.mk

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/lib/libcgroup.mk`
- Purpose: make fragment that compiles `lib/cgroup_util.c` once and links it into cgroup tests.
- Important symbols: `LIBCGROUP_C`, `LIBCGROUP_O`, include path injection for `lib/include`, and directory creation for object output.
- Dependencies: `$(selfdir)`/`$(OUTPUT)` conventions from the selftests build system.
- Integration role: avoids duplicating utility code across many controller test binaries.
- Risks: only one source file is included; any future utility split would need this manifest updated.
- Study notes: build glue is thin but important, because most cgroup tests assume `cgroup_util.h` and the shared object are available.
