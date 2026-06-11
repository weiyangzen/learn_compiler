# Research: sources/elfutils/tests/run-line2addr.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-line2addr.sh`
Purpose: validates reverse mapping from source line to code address via `line2addr` on several fixtures.

Important symbols/configuration: `line2addr -e <file> file:line ...`; expected outputs show either absolute addresses or section-relative forms like `(.text)+0x...` and multiple matches for the same line.

Dependencies/integration: depends on `line2addr`, five fixture files, and `test-subr.sh`. Integration role is the inverse of `addr2line`, stressing ambiguous/multi-match source lines.

Risks/study notes: demonstrates that a single source line may map to multiple instruction addresses. Boundary handling is visible where nonexistent lines still resolve to nearby statements (for example `b.c:1 -> ...:4`).
