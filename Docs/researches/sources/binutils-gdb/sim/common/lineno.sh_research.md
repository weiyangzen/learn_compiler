# Research: sources/binutils-gdb/sim/common/lineno.sh

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/lineno.sh`
- Purpose: rewrites shell scripts on the fly so literal `$LINENO` and `$0` references become stable numeric/file values before execution.
- Important symbols/configuration: requires `<script> <tempfile> [script args]`; AWK replaces `[$]LINENO` with `NR + 1` and `"$0"` with the source filename, executes the temp file, then deletes it.
- Dependencies/integration: used by `local.mk` to run `genmloop.sh` with reliable line numbers for emitted `#line` directives.
- Risks/study notes: substitution is purely textual, so it will also rewrite literal occurrences that were not meant as shell variables.
