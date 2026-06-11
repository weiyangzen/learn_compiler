# Research: sources/elfutils/tests/run-debugaltlink.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debugaltlink.sh`
Purpose: verifies `.gnu_debugaltlink` parsing with `${abs_builddir}/debugaltlink`. It compares exact filename/build-id mappings for several fixtures and one explicit “no section” case. Integration role is alternate-debug-file resolution metadata, complementary to build-id tests. Risk: output is fully hardcoded and tied to fixture hashes.
