# Research: sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/cpu-warn1.s`
Purpose: warning test for `.cpu` conflicting with `--mcpu`. Important symbols/config: source `.cpu EM` plus harness `--mcpu=arc700`, expected warning. Dependencies: override warning logic. Integration role: ensures conflict is surfaced, not silent. Risks/study: directive line itself carries expected message annotation.
