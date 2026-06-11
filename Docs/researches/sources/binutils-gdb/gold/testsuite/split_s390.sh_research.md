# Research: sources/binutils-gdb/gold/testsuite/split_s390.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_s390.sh`
- Purpose: large oracle for s390/s390x split-stack transformations across unconditional/conditional calls, add-immediate variants, non-split callees, matcher failures, and mixed-mode rejection.
- Deps/role: many regex checks against disassembly and diagnostics. Risk/study: architecture/disassembler-string sensitive; comments map each output to a specific fixture.
