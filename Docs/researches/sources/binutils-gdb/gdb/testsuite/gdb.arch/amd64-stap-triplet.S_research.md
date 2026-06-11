# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.S`
Similar stap-note fixture, but the probe operand was rewritten from `-4@-4(%rbp)` to equivalent “triplet displacement” syntax `-4@-4+16-16(%rbp)`. Important content is again the `.note.stapsdt` string payload and surrounding probe labels. Integration role is ensuring GDB normalizes/evaluates additive displacement triplets correctly. Study note: comments preserve the original form for comparison.
