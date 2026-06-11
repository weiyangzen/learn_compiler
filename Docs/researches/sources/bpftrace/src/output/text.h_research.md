# Research: sources/bpftrace/src/output/text.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/text.h`
- Purpose: declares `TextOutput`.
- Important symbols: public `primitive()` helper for formatting a single `Primitive` without wrapping it in a `Value`.
- Dependencies: `output/output.h`, `<iostream>`.
- Integration role: default concrete `Output` backend and the formatter used indirectly by `Primitive` stream insertion.
- Risks: stream references are external and not owned; error and normal streams can diverge by caller choice.
- Study notes: constructor defaults mirror standard CLI expectations: stdout for values, stderr for warnings/errors.
