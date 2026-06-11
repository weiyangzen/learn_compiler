# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/subsym.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/subsym.s`
Purpose: exercises string substitution built-ins: `$symlen`, `$symcmp`, `$firstch`, `$lastch`, `$isdefed`, `$ismember`, `$iscons`, `$isname`, `$isreg`, `$structsz`, and `$structacc`. It uses `.asg`, forced substitution syntax `:SYMBOL:`, `.mmregs`, and a small `tag .struct 10` definition. Integration role is assembler string/meta-function coverage; risks are intentionally architecture-sensitive register detection and TI-compatibility edge cases called out in comments.
