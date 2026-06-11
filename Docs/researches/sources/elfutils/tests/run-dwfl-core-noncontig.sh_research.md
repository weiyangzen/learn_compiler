# Research: sources/elfutils/tests/run-dwfl-core-noncontig.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwfl-core-noncontig.sh`
- Purpose/integration: tests libdwfl handling of core files with non-contiguous segments and nested module address spaces. It first runs a dedicated helper, then normalizes `unstrip -n --core` output through `sed`, `cut`, and `sort` to compare only base/build-id tuples that should remain stable across installations.
- Risks/study notes: one of the more environment-aware tests; it deliberately strips volatile path details. Still depends on a prerecorded core captured from a specific systemd-coredump/kernel/userspace setup.
