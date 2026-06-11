# Research: sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-regtype-mismatch-relaxed.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-regtype-mismatch-relaxed.s`
Purpose: warning testcase for relaxed register-type mismatch handling. Symbols/config: `foo`; intentionally uses `%f` where `%r` is expected, `%r` where `%v` is expected, etc. Dependencies/integration: register-class validator under relaxed warning mode. Risks/study: contrasts with strict mode to show policy differences.
