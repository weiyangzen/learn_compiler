# Research: sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-mcpu.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-override-mcpu.s`
Purpose: source `.cpu`/`.fpu` interaction with external `--mcpu`. Important symbols/config: `.cpu arm7tdmi`, `.fpu softvfp`. Dependencies: command-line override and attribute reset logic. Integration role: tests precedence of source directives vs harness options. Risks/study: behavior depends on runner flags.
