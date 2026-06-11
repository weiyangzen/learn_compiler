# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-areg-zero.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-areg-zero.s`
Purpose: warning-mode variant of zero/omitted base/index syntax coverage. Symbols/config: same accepted matrix as `zarch-base-index-0.s`, but likely run expecting warnings when `%r0`/`0` acts as omitted base. Dependencies/integration: diagnostic policy rather than pure syntax. Risks/study: important for warning behavior compatibility.
