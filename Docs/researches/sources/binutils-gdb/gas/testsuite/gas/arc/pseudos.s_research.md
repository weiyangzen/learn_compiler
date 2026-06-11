# Research: sources/binutils-gdb/gas/testsuite/gas/arc/pseudos.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/pseudos.s`
Purpose: pseudo-instruction lowering test, especially branch predicate aliases. Important symbols/config: `push/pop` and many `brgt/brhi/brle` forms annotated with intended canonical encodings. Dependencies: pseudo-op expander and comparison-immediate normalization. Integration role: checks semantic rewriting into real branch opcodes. Risks/study: comments are the study guide; they describe exact lowering targets.
